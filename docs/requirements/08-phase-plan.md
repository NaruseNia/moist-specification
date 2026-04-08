# 要件定義書 — 第8章: フェーズ計画

← [制約事項](07-constraints.md) | [インデックスへ](../README.md)

---

## Phase 1: MVP（最小動作プロダクト）

最小限の言語機能でエンドツーエンドのコンパイルを実現する。

**スコープ**:
- 基本型 (`i32`, `bool`)
- 変数 (`let`, `let mut`, `const`)
- 関数定義・呼び出し
- `if` / `else`, `for`, `while`
- Scoreboard レジスタ (L1) のみ使用
- `mcasm { }` ブロック、`/` 生コマンド
- `#[event(load)]`, `#[event(tick)]`
- `moist init`, `moist build`

**成果物**: 基本的なデータパックを生成できるコンパイラ

---

## Phase 2: 型システム拡充

**スコープ**:
- 座標型 (`abspos`, `relpos`, `eyepos`, `anypos`) と型安全性検証
- `f32`（固定小数点）
- `struct`, `enum`
- `Option<T>`, `Result<T, E>`, エラーセット
- `match` パターンマッチング（網羅性チェック）
- NBT Storage (L3) サポート
- 基本的な最適化（定数畳み込み、ピープホール）

---

## Phase 3: エンティティ・非同期

**スコープ**:
- `entity` キーワードとカスタムエンティティ型
- エンティティイベント（`#[event(tick)]` on entity）
- セレクタループ（`for (@e[...]) |z| { }`）
- `async fn` / `sleep` / コンテキスト保存
- 並列実行モデル（`SW_CONTEXT`）
- ヒープ管理（`ALLOC` / `FREE`）

---

## Phase 4: 高度な機能

**スコープ**:
- `timeline` ブロック
- `task::spawn` / `task.cancel()`
- マクロシステム（`macro` キーワード）
- `comptime` コンパイル時実行
- `unsafe` ブロック
- 標準ライブラリ（`std::math`, `std::world`, `std::entity`）
- `moist watch` ホットリロード

---

## Phase 5: 最適化・ポリッシュ

**スコープ**:
- レジスタ割り当て（グラフ彩色アルゴリズム完全実装）
- インライン展開・TCO
- Write-back キャッシュ
- マクロ・プリコンパイル
- リリースビルド最適化
- 充実したエラーメッセージ（[OPEN-003](../design-todo.md#open-003)）
- ドキュメント・チュートリアル
- パッケージ管理システム（[OPEN-002](../design-todo.md#open-002)）
- モジュールシステム（[OPEN-001](../design-todo.md#open-001)）
