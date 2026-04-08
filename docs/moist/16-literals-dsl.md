# Moist 言語仕様 — 第16章: リテラルと DSL

← [comptime](15-comptime.md) | 次 → [型修飾子](17-type-modifiers.md)

---

## 16.1 座標リテラル

座標は専用のリテラル構文で直接記述できる。`abs!()` 等のマクロ形式は廃止。

```moist
let p1 = 100 64 100;    // abspos リテラル（絶対座標）
let p2 = ~0 ~1 ~0;      // relpos リテラル（相対座標）
let p3 = ^ ^ ^5;        // eyepos リテラル（ローカル座標）
```

### 変数補間

```moist
let offset = 2.5;
let p = ~0 ~{offset} ~0;  // relpos に変数を補間

let x = 100;
let z = 200;
let floor = {x} 64 {z};   // abspos に変数を補間
```

### 座標演算

```moist
let base: abspos = 100 64 100;
let above = base + (0 1 0);   // abspos + offset
```

## 16.2 TextComponent リテラル

```moist
let msg = t"Level Up!" { color: "gold", bold: true }
        + t" {player.name}" { color: "aqua" };

// クリックイベント付き
let link = t"プロフィールを見る" {
    color: "yellow",
    underlined: true,
    click_event: run_command("/profile"),
};
```

`+` 演算子で TextComponent を連結。内部的に JSON 配列として結合される。

## 16.3 アイテムリテラル (1.21 Data Components)

```moist
const ICE_WAND = comptime item!(minecraft:iron_sword [
    minecraft:item_name = t"氷結のレイピア" { color: "aqua" },
    minecraft:custom_data = { is_skill_weapon: 1b },
    minecraft:max_damage = 100,
    minecraft:enchantments = {
        levels: { "minecraft:sharpness": 3 }
    },
]);
```

**構文**: `item!(<namespace:id> [ <component_key> = <value>, ... ])`

### ランタイムコンポーネントチェック

```moist
if sword.components.has(minecraft:food) {
    // このアイテムは食べ物として機能する
}
```
