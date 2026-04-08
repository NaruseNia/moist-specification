# Moist 言語仕様 — 第15章: コンパイル時実行 (comptime)

← [モジュールシステム](14-modules.md) | 次 → [リテラルと DSL](16-literals-dsl.md)

---

## 15.1 概要

Zig スタイルのビルド時実行機能。コンパイル時に計算できるものは事前に計算し、実行時コストをゼロにする。

## 15.2 comptime ブロック

`comptime { }` ブロック内のコードはコンパイル時に実行される。

```moist
const SIN_TABLE = comptime {
    var table: [3600]i32 = undefined;
    for 0..3600 |i| {
        // 0.1度単位の sin テーブル（x1000 固定小数点）
        table[i] = (math::raw_sin(i / 10.0) * 1000.0) as i32;
    }
    return table;
};
```

実行時は `SIN_TABLE[angle * 10]` の配列アクセスのみで sin 値を参照できる。

## 15.3 条件付きコード生成

```moist
if (comptime debug_mode) {
    log!("Debug: value = {}", x);
}
```

`comptime` 条件が false の場合、そのブロック全体がコンパイル出力から除外される。

## 15.4 comptime アイテム定義

実行時コストゼロのアイテム定数:

```moist
const ICE_WAND = comptime item!(minecraft:iron_sword [
    minecraft:item_name = t"氷結のレイピア" { color: "aqua" },
    minecraft:custom_data = { is_skill_weapon: 1b },
    minecraft:max_damage = 100,
]);
```

## 15.5 comptime 関数

```moist
fn comptime_factorial(n: i32) i32 {
    if n <= 1 { return 1; }
    return n * comptime_factorial(n - 1);
}

const FACT_10 = comptime comptime_factorial(10);  // コンパイル時に計算
```
