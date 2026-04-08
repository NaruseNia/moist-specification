# McAsm Pro IR 仕様 — 第8章: 最適化パイプライン

← [並列実行](07-parallel-execution.md) | 次 → [mcfunction 変換](09-codegen.md)

---

## 8.1 レジスタ割り当て

仮想レジスタ (`%0`, `%1`, ...) を物理レジスタ (`#R0`〜`#R15`) にマッピングする。

### ステップ

1. **生存期間解析 (Liveness Analysis)**
   - 各基本ブロックで仮想レジスタの Live-in / Live-out を計算
   - 変数が「生きている」区間を特定

2. **干渉グラフ構築 (Interference Graph)**
   - 同時に生きているレジスタ間にエッジを構築
   - 同じ物理レジスタを使えないペアが確定する

3. **グラフ彩色 (Graph Coloring)**
   - 16色（`#R0`〜`#R15`）でグラフを彩色
   - 干渉しないレジスタ同士は同じ物理レジスタを共有

## 8.2 レジスタスピリング

物理レジスタ 16 本が不足した場合:

1. 使用頻度の低いレジスタを選択（スピル候補）
2. `STS` 命令でスタック（`.stack[n].locals`）に退避
3. 使用直前に `LDS` 命令で復元

**最適化方針**: `data` 命令はコスト大のため、ループ内スピリングを最小化する。

## 8.3 インライン展開

コストベースの関数埋め込み:

- 1〜2 命令の小関数を最優先でインライン展開
- `#[always_inline]` 指定は**無条件**展開
- `#[no_inline]` 指定は展開禁止
- `function` 命令のオーバーヘッド（関数呼び出しコスト）を削減

## 8.4 末尾再帰最適化 (TCO)

自己再帰呼び出しを末尾ジャンプに変換。`while` / `for` ループの実装基盤。

```asm
; TCO 前（スタック消費あり）
fn loop(n):
    if n == 0: RET
    process()
    CALL loop(n-1)

; TCO 後（スタック消費なし）
fn loop(n):
LOOP_HEAD:
    CMP #R0, 0
    JE EXIT
    CALL process
    SUBI #R0, 1
    JMP LOOP_HEAD
EXIT:
    RET
```

## 8.5 ピープホール最適化

冗長な命令を削除・結合:

```asm
; 最適化前: 不要な往復 MOV
MOV #R0, #R1
MOV #R1, #R0   ← 削除

; 最適化前: 加算の無駄な分割
ADDI #R0, 5
ADDI #R0, 3
; → ADDI #R0, 8 に畳み込み
```

## 8.6 定数畳み込み

コンパイル時に計算可能な式を事前解決:

```asm
; 最適化前
MOV #R0, 10
MOV #R1, 20
ADD #R0, #R1

; 最適化後
MOV #R0, 30
```

## 8.7 Write-back キャッシュ

オブジェクトフィールドの L3 (NBT) アクセス回数を最小化:

```asm
; 関数入口: フィールドをキャッシュ
LOAD_CACHE #R0, %boss, hp
LOAD_CACHE #R1, %boss, mp

; 演算（L1 Scoreboard のみ使用）
SUB #R0, 10
ADD #R1, 5

; 関数出口: 変更を NBT に書き戻し
FLUSH_CACHE %boss, hp   ; L3 に書き戻し
FLUSH_CACHE %boss, mp
```

## 8.8 マクロ・プリコンパイル

実行時マクロコストのゼロ化:
- 静的なパスで呼ばれるマクロは事前に展開してスタティック mcfunction に変換
- 動的引数が不要な箇所は直接コマンドに変換（マクロ実行コスト = 0）
