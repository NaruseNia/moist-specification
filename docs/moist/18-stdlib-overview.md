# Moist 言語仕様 — 第18章: 標準ライブラリ概要

← [型修飾子](17-type-modifiers.md) | [インデックスへ](../README.md)

---

## 18.1 std::math

数学関数と3Dベクトル演算。

```moist
use std::math;
use std::math::Vec3;

let s = math::sin(45.0);     // 固定小数点 sin (テーブル参照)
let c = math::cos(45.0);
let r = math::sqrt(2.0);

let v = Vec3 { x: 1.0, y: 0.0, z: 0.0 };
let d = v.dot(other);
let n = v.normalize();
let cross = v.cross(other);
```

### 実装方針

- `sin` / `cos`: `comptime` 生成のルックアップテーブル（3600エントリ・0.1度単位）
- `Vec3` 演算: `#[always_inline]` で Scoreboard 直接演算に展開

## 18.2 std::world

ワールド操作 API。

```moist
use std::world;

let t = world::get_time();
world::set_block(pos, minecraft:stone);
let b = world::get_block(pos);

if world::is_loaded(pos) {
    // チャンクがロードされている
}

let result = world::raycast(origin, direction, 20.0);
if result.is_hit {
    let hit_pos = result.pos;
    let hit_entity = result.hit_entity;  // Option<entity>
}
```

### RaycastResult

```moist
struct RaycastResult {
    is_hit: bool,
    pos: abspos,
    hit_entity: Option<entity>,
    hit_block: Option<block>,
    distance: f32,
}
```

`raycast` は末尾再帰最適化 (TCO) とアダプティブステップ調整で実装。

## 18.3 std::entity

エンティティ操作 API。

```moist
use std::entity;

let e = entity::spawn(minecraft:zombie, pos);
let found = entity::get_by_uuid(uuid);  // Option<entity>
```

## 18.4 std::print

```moist
use std::print;

std::print(t"Hello, {name}!" { color: "green" });
```

## 18.5 std::prelude

`use std::prelude::*` で自動インポートされる標準マクロ群（詳細は [12-macros.md](12-macros.md) を参照）。

## 18.6 実装状態

| モジュール | 実装状態 |
|-----------|---------|
| `std::math` | 仕様定義済み |
| `std::world` | 仕様定義済み |
| `std::entity` | 仕様定義済み |
| `std::print` | 仕様定義済み |
| `std::prelude` | マクロ一覧定義済み |
