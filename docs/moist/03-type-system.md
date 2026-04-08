# Moist 言語仕様 — 第3章: 型システム

← [字句構造](02-lexical.md) | 次 → [変数と定数](04-variables.md)

---

## 3.1 プリミティブ型

| 型名 | 内部表現 | 説明 |
|------|---------|------|
| `i32` | Scoreboard (32bit整数) | 整数型。Scoreboard ネイティブ |
| `f32` | Scoreboard (x1000 固定小数点) | 固定小数点数。内部的に1000倍してScoreboardに保持 |
| `bool` | Scoreboard (0/1) | 真偽値。0/1 に正規化される |

## 3.2 座標型

Minecraft のコマンド体系に直結する型階層。

| 型名 | リテラル例 | Minecraft 表現 | 内部表現 |
|------|-----------|---------------|---------|
| `abspos` | `100 64 100` | `100 64 100` | `double[3] + Tag:0` |
| `relpos` | `~0 ~1 ~0` | `~ ~1 ~` | `double[3] + Tag:1` |
| `eyepos` | `^ ^ ^5` | `^ ^ ^5` | `double[3] + Tag:2` |
| `anypos` | (抽象基底型) | 実行時にタグ判定 | `double[3] + Tag` |

### 型安全規則

- `abspos + eyepos` はコンパイルエラー（Minecraft の座標系混合不可制約に準拠）
- `eyepos.to_abs()` で明示的な絶対座標変換が必要

### スウィズル演算

```moist
let p: relpos = ~0 ~1 ~0;
let y = p.y;           // f32 を取り出す
let xz = p.xz;         // relpos の x, z 成分
p.xz += (~1, ~1);      // x, z を変更
```

### 変数補間

```moist
let offset = 2.5;
let p = ~0 ~{offset} ~0;  // relpos に変数を補間
```

## 3.3 その他の組み込み型

| 型名 | 説明 |
|------|------|
| `rot` | 回転 (yaw, pitch) ペア。相対指定 `~ ~` をサポート |
| `selector` | エンティティセレクタ `@e[...]`。コンパイル時にタグ・スコア条件を静的検証 |
| `block` | ブロック状態型（例: `minecraft:stone[levitation=true]`） |
| `nbt` | 生 NBT データ。`unsafe` ブロック内でのみ操作可能 |
| `entity` | エンティティ参照（内部は UUID） |
| `text` | TextComponent |

## 3.4 構造体 (struct)

```moist
struct PlayerStats {
    hp: f32,
    mp: f32,
    lvl: i32,
}
```

NBT Storage にマッピングされる。

## 3.5 列挙型 (enum)

```moist
enum SpellType {
    Fire,
    Ice,
    Thunder,
}
```

内部的に整数 ID として管理される。`match` 式と組み合わせて使用する。

## 3.6 タプル

多値返却に使用。NBT Storage 経由で受け渡し。

```moist
fn get_pos() -> (i32, i32, i32) { ... }
let (x, y, z) = get_pos();
```

## 3.7 Option\<T\>

```moist
fn find_target() -> Option<entity> { ... }

match find_target() {
    Some(t) => { /* t を使用 */ },
    None    => { /* 見つからなかった */ },
}
```

内部はタグ付き構造体（Scoreboard の 0/1 フラグ + 値）。

## 3.8 Result\<T, E\>

エラーハンドリングに使用。詳細は [10-error-handling.md](10-error-handling.md) を参照。

## 3.9 ポインタ（参照）

3種類の参照を定義:

| 参照型 | 内部表現 | 用途 |
|--------|---------|------|
| `&T` (ヒープ参照) | NBT `objects[]` のインデックス (整数) | 動的オブジェクトへの参照 |
| `entity` | UUID / セレクタ | エンティティへの参照 |
| `*path` | NBT パス文字列 | 超低レイヤーの直接パス参照 |

**制約**:
- ポインタ演算 (`ptr + 1`) は禁止。イテレータまたはインデックス指定を使用
- NULL は内部インデックス `-1` として定義
- アイテムの `custom_data` への参照シリアライズ: `to_raw()` / `Ref::from_raw()`

## 3.10 Vec3

`std::math` が提供する3Dベクトル構造体。

```moist
use std::math::Vec3;

let v = Vec3 { x: 1.0, y: 0.0, z: 0.0 };
let d = v.dot(other);
let n = v.normalize();
```

`#[always_inline]` 属性により Scoreboard 直接演算に展開される。

## 3.11 未確定事項

> ⚠️ ユーザー定義ジェネリクス（型パラメータ）の完全サポートは未決定。
> 詳細は [design-todo.md の OPEN-007](../design-todo.md#open-007) を参照。
