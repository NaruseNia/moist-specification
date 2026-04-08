# 要件定義書 — 第6章: 標準ライブラリ要件

← [ビルドシステム](05-build-system.md) | 次 → [制約事項](07-constraints.md)

---

## 6.1 std::math

| 関数/型 | 説明 | 実装方針 | 優先度 |
|---------|------|---------|--------|
| `sin(angle) -> f32` | 正弦関数 | comptime ルックアップテーブル (3600 entries, 0.1度単位) | Must |
| `cos(angle) -> f32` | 余弦関数 | 同上 | Must |
| `sqrt(x) -> f32` | 平方根 | 逐次計算またはテーブル | Should |
| `Vec3` | 3Dベクトル構造体 | `#[always_inline]` でスコアボード直接展開 | Must |
| `Vec3::dot()` | 内積 | インライン展開 | Must |
| `Vec3::normalize()` | 正規化 | `sqrt` 依存 | Should |
| `Vec3::cross()` | 外積 | インライン展開 | Should |

## 6.2 std::world

| 関数 | 説明 | 優先度 |
|------|------|--------|
| `get_time() -> i32` | ワールド時間取得 | Must |
| `set_block(pos, block)` | ブロック設置 | Must |
| `get_block(pos) -> block` | ブロック取得 | Must |
| `is_loaded(pos) -> bool` | チャンクロード確認 | Should |
| `raycast(origin, dir, max) -> RaycastResult` | レイキャスト | Should |

`raycast` は末尾再帰最適化 (TCO) とアダプティブステップ調整で実装。

## 6.3 std::entity

| 関数 | 説明 | 優先度 |
|------|------|--------|
| `spawn(type, pos) -> entity` | エンティティ生成 | Must |
| `get_by_uuid(uuid) -> Option<entity>` | UUID でエンティティ検索 | Should |

## 6.4 std::prelude（標準マクロ）

`use std::prelude::*` で自動インポートされる。

| マクロ | 説明 | 優先度 |
|--------|------|--------|
| `msg!(text)` | チャットメッセージ送信 | Must |
| `action!(text)` | アクションバー表示 | Should |
| `error!(text)` | エラーメッセージ表示 | Should |
| `log!(text)` | デバッグログ | Must |
| `damage!(amount, type)` | ダメージ適用 | Should |
| `knockback!(x, y, z)` | ノックバック適用 | Should |
| `chance!(percent)` | 確率判定 | Should |
| `once!(block)` | 一度だけ実行 | Could |
| `mark!()` | デバッグマーカー | Could |
| `here!()` | 現在位置マーカー | Could |
