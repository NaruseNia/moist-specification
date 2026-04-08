# Moist / McAsm Pro 仕様書 インデックス

Minecraft の mcfunction にトランスパイルされる高水準言語 **Moist** と、その中間表現 **McAsm Pro** の仕様書群。

---

## ドキュメント構成

### [moist/](moist/) — Moist 言語仕様

| ファイル | 内容 |
|---------|------|
| [01-overview.md](moist/01-overview.md) | 概要・アーキテクチャ・設計原則 |
| [02-lexical.md](moist/02-lexical.md) | 字句構造・キーワード・コメント |
| [03-type-system.md](moist/03-type-system.md) | 型システム全般（プリミティブ、座標型、複合型、ポインタ） |
| [04-variables.md](moist/04-variables.md) | 変数・定数宣言 |
| [05-functions.md](moist/05-functions.md) | 関数定義・インライン・戻り値 |
| [06-control-flow.md](moist/06-control-flow.md) | 制御フロー（if/for/while/セレクタループ） |
| [07-async.md](moist/07-async.md) | 非同期処理（async fn / sleep / timeline / task） |
| [08-entity-system.md](moist/08-entity-system.md) | エンティティ定義・VTable・動的キャスト |
| [09-event-system.md](moist/09-event-system.md) | イベントシステム（アトリビュート方式） |
| [10-error-handling.md](moist/10-error-handling.md) | エラーハンドリング（エラーセット / try / catch） |
| [11-pattern-matching.md](moist/11-pattern-matching.md) | パターンマッチング（match / 網羅性チェック） |
| [12-macros.md](moist/12-macros.md) | マクロシステム（ユーザー定義マクロ / 標準マクロ） |
| [13-low-level-access.md](moist/13-low-level-access.md) | 低レイヤーアクセス（mcasm / 生コマンド / unsafe） |
| [14-modules.md](moist/14-modules.md) | モジュールシステム ⚠️ 設計中 |
| [15-comptime.md](moist/15-comptime.md) | コンパイル時実行（comptime） |
| [16-literals-dsl.md](moist/16-literals-dsl.md) | リテラル・DSL（座標 / TextComponent / アイテム） |
| [17-type-modifiers.md](moist/17-type-modifiers.md) | 型修飾子（atomic / volatile / persistent / readonly） |
| [18-stdlib-overview.md](moist/18-stdlib-overview.md) | 標準ライブラリ概要 |

### [mcasm/](mcasm/) — McAsm Pro IR 仕様

| ファイル | 内容 |
|---------|------|
| [01-architecture.md](mcasm/01-architecture.md) | アーキテクチャ概要・抽象マシンモデル |
| [02-registers.md](mcasm/02-registers.md) | レジスタ定義（物理 / 仮想 / 特殊） |
| [03-memory-model.md](mcasm/03-memory-model.md) | 3層記憶階層・NBT メモリマップ |
| [04-instruction-set.md](mcasm/04-instruction-set.md) | 命令セット全覧 |
| [05-calling-convention.md](mcasm/05-calling-convention.md) | 呼び出し規約・ディスパッチャ |
| [06-heap-management.md](mcasm/06-heap-management.md) | ヒープ管理（ALLOC / FREE / 断片化対策） |
| [07-parallel-execution.md](mcasm/07-parallel-execution.md) | 並列実行モデル・コンテキスト保存 |
| [08-optimization.md](mcasm/08-optimization.md) | 最適化パイプライン |
| [09-codegen.md](mcasm/09-codegen.md) | mcfunction 変換規則・出力構造 |
| [10-name-mangling.md](mcasm/10-name-mangling.md) | ネームマングリング規則 |

### [requirements/](requirements/) — 要件定義

| ファイル | 内容 |
|---------|------|
| [01-overview.md](requirements/01-overview.md) | プロジェクト概要・目的・スコープ |
| [02-system-architecture.md](requirements/02-system-architecture.md) | システム構成・コンポーネント一覧 |
| [03-functional-requirements.md](requirements/03-functional-requirements.md) | 機能要件 (FR-001〜FR-012) |
| [04-nonfunctional-requirements.md](requirements/04-nonfunctional-requirements.md) | 非機能要件 (NFR-001〜NFR-004) |
| [05-build-system.md](requirements/05-build-system.md) | ビルドシステム要件 (moist CLI / moist.toml) |
| [06-stdlib-requirements.md](requirements/06-stdlib-requirements.md) | 標準ライブラリ要件 |
| [07-constraints.md](requirements/07-constraints.md) | 制約・前提条件 |
| [08-phase-plan.md](requirements/08-phase-plan.md) | フェーズ計画 |

### [design-todo.md](design-todo.md) — 設計未確定事項・課題一覧 ⚠️

---

## バージョン

- 仕様バージョン: `v0.1.0`
- 作成日: 2026-04-08
- ターゲット: Minecraft Java Edition 1.20.2+ / 1.21+
