# Moist 言語仕様 — 第5章: 関数

← [変数と定数](04-variables.md) | 次 → [制御フロー](06-control-flow.md)

---

## 5.1 関数定義

```moist
fn add(a: i32, b: i32) -> i32 {
    a + b
}
```

- 戻り値型は `->` の後に記述
- 戻り値なしの場合は `-> void` または省略可
- 最後の式が暗黙の `return` となる（Rust と同様）

## 5.2 インライン関数

```moist
inline fn fast_op(val: i32) -> i32 {
    val * 2 + 1
}
```

コンパイラが呼び出し元に関数本体を直接埋め込む。`function` 命令のオーバーヘッドを削減。

### アトリビュートによる制御

```moist
#[always_inline]
fn must_inline(x: i32) -> i32 { x + 1 }

#[no_inline]
fn never_inline(x: i32) -> i32 { heavy_computation(x) }
```

## 5.3 戻り値の実装

| 戻り値の型 | IR レベルの受け渡し方法 |
|-----------|----------------------|
| プリミティブ (`i32`, `f32`, `bool`) | `#RV` レジスタ |
| 構造体 / 複合型 | `mcasm:heap .last_return` 経由 |
| エラー情報 | `#ERR_ID` レジスタ (0 = 成功) |

## 5.4 メソッド

エンティティや構造体に関連付けられた関数:

```moist
entity Boss zombie {
    fn attack(mut self, target: entity) {
        // self はボスエンティティ (@s)
    }
}
```

`mut self` は自身を変更できることを示す。
