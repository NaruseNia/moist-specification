# 要件定義書 — 第5章: ビルドシステム要件

← [非機能要件](04-nonfunctional-requirements.md) | 次 → [標準ライブラリ](06-stdlib-requirements.md)

---

## 5.1 moist CLI コマンド

| コマンド | 説明 | 優先度 |
|---------|------|--------|
| `moist init` | プロジェクト雛形と `moist.toml` を生成 | Must |
| `moist build` | `.moist` をコンパイルし mcfunction を出力 | Must |
| `moist build --release` | リリースビルド（マングリング短縮化・最大最適化） | Should |
| `moist watch` | ファイル変更検知 → 自動ビルド → ホットリロード | Should |

> ⚠️ リリースビルドの詳細仕様は未確定。[design-todo.md OPEN-004](../design-todo.md#open-004) を参照。

## 5.2 moist.toml 構成

```toml
[project]
name = "my_datapack"
version = "1.0.0"
minecraft_version = "1.21"
namespace = "mypack"

[build]
optimization_level = "speed"   # "speed" | "memory" | "safe"
strip_debug = false

[dependencies]
std = "0.1.0"
raycaster_pro = { git = "https://example.com/raycaster_pro.git" }
```

> ⚠️ パッケージ管理・依存解決の詳細仕様は未確定。[design-todo.md OPEN-002](../design-todo.md#open-002) を参照。

## 5.3 最適化レベル

| レベル | 説明 |
|--------|------|
| `speed` | Scoreboard / Entity を最大活用。NBT 書き込み最小化（MSPT 優先） |
| `memory` | NBT Storage を積極活用。エンティティ数・スコアボード項目数を節約 |
| `safe` | 全操作に境界チェック・型チェック命令を挿入（デバッグ・堅牢性優先） |

## 5.4 出力ディレクトリ構造

```
build/
├── data/
│   └── <namespace>/
│       ├── functions/          # .mcfunction ファイル群
│       ├── tags/functions/     # tick.json, load.json
│       ├── advancements/       # イベントトリガー用
│       └── item_modifiers/     # Data Components 操作用
└── resourcepack/               # リソースパック連携（将来）
```
