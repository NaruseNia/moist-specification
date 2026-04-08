# McAsm Pro IR 仕様 — 第7章: 並列実行モデル

← [ヒープ管理](06-heap-management.md) | 次 → [最適化](08-optimization.md)

---

## 7.1 問題: グローバルレジスタ競合

`execute as @e[...]` で複数エンティティが同時に実行されると、
グローバルな Scoreboard レジスタ (`#R0` 等) の値が競合して破壊される。

```mcfunction
# 問題: エンティティAとBが同時に #R0 を使用
execute as @e[tag=boss] run function ns:boss_tick
# → エンティティAが #R0 = 10 にセット
# → エンティティBが #R0 = 20 にセット (Aの値が上書き)
# → エンティティAが #R0 を読む → 20 (壊れた値)
```

## 7.2 解決策: SW_CONTEXT

`SW_CONTEXT @s` 命令により、レジスタをエンティティローカルのスコアボードにリマップする。

```mcfunction
# SW_CONTEXT の実装イメージ
# グローバル #R0 → @s エンティティの個別スコアへ
scoreboard players operation @s mcasm_r0 = #R0 mcasm
# ... 処理（@s のスコアを #R0 として使用）...
scoreboard players operation #R0 mcasm = @s mcasm_r0
```

## 7.3 非同期コンテキスト保存

`sleep` / `AFTER` 命令実行時のコンテキスト保存フロー:

```
1. ローカル変数・必要レジスタを NBT Storage に退避
     storage magic_stack[<context_id>].<var_name>
2. 一意のコンテキスト ID を発行（Scoreboard カウンタで管理）
3. schedule function <resume_func> <Nt> で再開を予約
4. 現在の関数は終了（チックを返す）

再開時:
1. コンテキスト ID から storage magic_stack[<context_id>] を参照
2. NBT から変数を復元
3. 処理継続
```

## 7.4 複数プレイヤーの並列非同期

複数プレイヤーが同じ `async fn` を同時に実行する場合:
- 各実行に一意のコンテキスト ID を割り当て
- `storage mcasm:memory contexts."<ID>".var` として隔離

### コンテキスト ID 発行仕様（確定）

**方式: Scoreboard カウンタ方式**

| 要素 | 詳細 |
|------|------|
| Objective | `mcasm_ctx` |
| カウンタ | 仮想プレイヤー `#NEXT_CTX_ID` (初期値: 1) |
| ID 型 | 32bit 整数（使い捨て・再利用なし） |

```mcfunction
# async fn プロローグ: ID 発行（アトミック処理）
scoreboard players operation #CURRENT_CTX mcasm_ctx = #NEXT_CTX_ID mcasm_ctx
scoreboard players add #NEXT_CTX_ID mcasm_ctx 1
```

**コンテキストデータの管理**:
```
storage mcasm:memory contexts."<ID>":
  ├── stack[]      # ローカル変数スピル
  ├── registers    # 退避されたレジスタ値
  └── locals       # async fn スコープ変数
```

**async fn 完了時**: `contexts."<ID>"` 以下を `data remove` で削除。

**設計根拠**:
- UUID はNBT Storage (L3) にしか格納できず、NBT Tax が増大するため不採用
- プレイヤー固有 Scoreboard は同一プレイヤーの並列実行で衝突するため不採用
- Scoreboard カウンタは L1 で動作し、同一チック内でアトミックに発行可能

## 7.5 PARALLEL_EXEC 命令

全マッチエンティティに対して関数を並列実行:

```asm
PARALLEL_EXEC @e[tag=boss], boss_tick_handler
```

**mcfunction 展開**:
```mcfunction
execute as @e[tag=boss] run function ns:boss_tick_handler
```

内部的に `SW_CONTEXT @s` が自動挿入され、レジスタ競合を防ぐ。
