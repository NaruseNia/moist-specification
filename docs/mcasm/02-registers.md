# McAsm Pro IR 仕様 — 第2章: レジスタ

← [アーキテクチャ](01-architecture.md) | 次 → [メモリモデル](03-memory-model.md)

---

## 2.1 物理レジスタ

全レジスタは Scoreboard オブジェクト `mcasm` 上の仮想プレイヤーとして実装される。

| レジスタ | 用途 | 退避責任 |
|---------|------|---------|
| `#R0` 〜 `#R7` | 汎用レジスタ | **Caller-saved** (呼び出し側退避) |
| `#R8` 〜 `#R15` | 汎用レジスタ | **Callee-saved** (呼び出し先退避) |
| `#SP` | スタックポインタ | NBT `.stack[]` の末尾インデックス |
| `#BP` | ベースポインタ | 現在のフレームの起点インデックス |
| `#RV` | 戻り値レジスタ | プリミティブ型の返却値 |
| `#P0` 〜 `#P3` | ポインタレジスタ | NBT パス文字列保持 (マクロ連携用) |
| `#ERR_ID` | エラー ID レジスタ | 0 = 成功、非0 = エラーコード |
| `#HEAP_NEXT` | ヒープ末尾カウンタ | `objects[]` の次の空きインデックス |

## 2.2 仮想レジスタ

Moist フロントエンドは**無制限**の仮想レジスタ `%0, %1, %2, ...` を出力する。
バックエンドのレジスタ割り当てフェーズで物理レジスタ (`#R0`〜`#R15`) にマッピングされる。
物理レジスタが不足した場合はスタックにスピリングされる。

## 2.3 Minecraft での実装

```mcfunction
# Scoreboard オブジェクトの初期化
scoreboard objectives add mcasm dummy

# レジスタ操作例
scoreboard players set #R0 mcasm 42
scoreboard players add #R0 mcasm 1
scoreboard players operation #R1 mcasm = #R0 mcasm
```

## 2.4 レジスタ数の制約

物理レジスタは `#R0`〜`#R15` の**16本**。
複雑な関数で仮想レジスタが 16 本を超える場合、グラフ彩色アルゴリズムによるスピリングが発生する。詳細は [08-optimization.md の 8.2 節](08-optimization.md#82-レジスタスピリング) を参照。
