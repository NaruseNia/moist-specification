# Moist 言語仕様 — 第2章: 字句構造

← [概要](01-overview.md) | 次 → [型システム](03-type-system.md)

---

## 2.1 キーワード

```
let     mut     const     fn      return
if      else    match     for     while     break     continue
struct  enum    entity    mod     use       pub
async   sleep   timeline  task
try     catch   error
unsafe  mcasm   volatile  atomic  persistent  readonly
inline  comptime
macro   self    true    false
```

## 2.2 コメント

```moist
// 行コメント
/* ブロックコメント */
/// ドキュメンテーションコメント
```

## 2.3 識別子

Rust と同等の識別子規則。`snake_case` を推奨。

- 先頭は英字またはアンダースコア
- 以降は英数字またはアンダースコア
- キーワードは識別子として使用不可

## 2.4 数値リテラル

```moist
42          // i32 整数リテラル
3.14        // f32 固定小数点リテラル
0xFF        // 16進数
0b1010      // 2進数
1_000_000   // 区切り文字付き
```

## 2.5 座標リテラル

座標は専用のリテラル記法で直接記述できる（詳細は [16-literals-dsl.md](16-literals-dsl.md) を参照）:

```moist
100 64 100    // abspos リテラル
~0 ~1 ~0      // relpos リテラル
^ ^ ^5        // eyepos リテラル
```
