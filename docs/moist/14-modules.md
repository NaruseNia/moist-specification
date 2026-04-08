# Moist 言語仕様 — 第14章: モジュールシステム

← [低レイヤーアクセス](13-low-level-access.md) | 次 → [comptime](15-comptime.md)

---

> ⚠️ **このチャプターは設計中です。**
> 基本方針のみ記載しており、詳細は未確定。
> [design-todo.md の OPEN-001](../design-todo.md#open-001) も参照。

---

## 14.1 モジュール宣言（基本方針）

```moist
mod spells;      // spells.moist または spells/ ディレクトリ
mod entities;
```

## 14.2 インポート

```moist
use std::math::Vec3;
use std::world::raycast;
use crate::spells::Fireball;
```

## 14.3 可視性

```moist
pub fn public_function() { ... }    // 外部から参照可能
fn private_function() { ... }       // モジュール内のみ
```

## 14.4 未決定事項

以下は未確定であり、今後の設計が必要:

- ファイルベース vs 明示的宣言の名前解決規則
- 循環参照の検出と扱い
- `pub(crate)` / `pub(super)` 等の細粒度可視性
- 外部パッケージのインポート規則
- `use` によるエイリアスと再エクスポート
