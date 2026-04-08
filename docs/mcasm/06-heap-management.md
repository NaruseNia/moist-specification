# McAsm Pro IR 仕様 — 第6章: ヒープ管理

← [呼び出し規約](05-calling-convention.md) | 次 → [並列実行](07-parallel-execution.md)

---

## 6.1 ヒープ構造

`mcasm:memory .heap` 以下に配置:

```
.heap:
  objects[]       ← オブジェクト実体配列（インデックスで参照）
  free_stack[]    ← 解放済みインデックスの再利用プール
  （next_idx = Scoreboard #HEAP_NEXT で管理）
```

## 6.2 ALLOC アルゴリズム

```
ALLOC %dest, Type:
  1. data get storage mcasm:memory .heap.free_stack[-1] で空きを確認
  2. 空きあり:
     free_stack の末尾を取り出し（POP）
     そのインデックスを %dest に格納
  3. 空きなし:
     #HEAP_NEXT の現在値を %dest に格納
     data modify storage ... .heap.objects append value {}
     #HEAP_NEXT += 1
  4. objects[%dest] に Type の初期構造を書き込み
```

## 6.3 FREE アルゴリズム

```
FREE %ref:
  1. objects[%ref] を {__free__: 1b} マーカーで上書き
     ※ data remove は禁止: インデックスがズレるため
  2. %ref を free_stack に PUSH
     data modify storage ... .heap.free_stack append value <ref_value>
```

## 6.4 NULL ポインタ

インデックス `-1` を NULL と定義。
全ポインタ参照前に NULL チェックを挿入（`unsafe` ブロック内では省略可能）。

```asm
; NULL チェック例
CMP %ref, -1
JE NULL_HANDLER
; ... 安全にアクセス
```

## 6.5 断片化対策

### 6.5.1 仮想アドレス方式（ポインタテーブル）

```
pointer_table: [論理ID → 実インデックス]
```

論理 ID と実インデックスを分離することで、`data remove` によるリスト圧縮後もポインタが有効。
ユーザーコードは論理 ID のみを扱い、実インデックスの変化を意識しない。

### 6.5.2 世代別管理 (Generational Storage)

| 分類 | 配置先 | 対象の例 | 生存期間 |
|------|-------|---------|---------|
| Short-lived | L2 (Marker Entity) | 弾幕、パーティクルデータ | 数チック〜数秒 |
| Long-lived | L3 (NBT Storage) | プレイヤーデータ、ワールド状態 | 分〜無制限 |

一定チック生存後に L2 → L3 へ自動昇格 (Promote)。

### 6.5.3 バックグラウンド・コンパクション

毎チック 1 要素だけ検査・整理する低負荷なインクリメンタル GC。
`{__free__: 1b}` マーカーを持つエントリをゆっくり整理する。

### 6.5.4 スリープ & スワップ

非アクティブオブジェクトをシリアライズして別ストレージ（`mcasm:cold`）に隔離。
アクセス時にオンデマンドで復元する。

## 6.6 未確定事項

> ⚠️ ALLOC でのメモリ不足 (heap full) 時の挙動は未確定。
> 詳細は [design-todo.md の ISSUE-005](../design-todo.md#issue-005) を参照。
