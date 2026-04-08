# 設計未確定事項・技術課題一覧

> ここに記録されている項目は、Gemini との議論で「まだ確定していない」と明示された箇所、
> または現時点で実装上の問題が予想される技術課題である。
> 設計が固まり次第、対応する仕様書ファイルに反映し、本ファイルから削除すること。

---

## ステータス凡例

| マーク | 意味 |
|--------|------|
| ❓ | 設計未着手 |
| 🔄 | 議論中 |
| ⚠️ | 技術的に困難・要調査 |
| ✅ | 解決済み（削除待ち） |

---

## OPEN: 設計未確定事項

### OPEN-001 ❓ モジュールシステム (`mod`) の詳細設計

**場所**: [moist/14-modules.md](moist/14-modules.md)

**未確定の内容**:
- `mod` キーワードによる名前解決の規則（ファイルベース vs 明示的宣言）
- 循環参照の検出と扱い
- `pub` / `pub(crate)` / `pub(super)` など可視性修飾子の粒度
- 外部パッケージ (依存クレート) のインポート方法
- `use` によるエイリアス・再エクスポートの規則

**参考**: Rust の `mod` システムが近いが、Minecraft の名前空間との整合性を考慮する必要がある。

---

### OPEN-002 ❓ パッケージ管理・依存解決 (`moist.toml`)

**場所**: [requirements/05-build-system.md](requirements/05-build-system.md)

**未確定の内容**:
- パッケージレジストリの有無（crates.io 相当）と URL
- Git 依存（`{ git = "..." }`）の lock ファイル仕様
- バージョン解決アルゴリズム（SemVer / CalVer / その他）
- `moist update` コマンドの仕様
- バイナリ配布 vs ソース配布の選択

---

### OPEN-003 ❓ コンパイルエラー表示 (Diagnostics) のフォーマット

**場所**: [requirements/04-nonfunctional-requirements.md](requirements/04-nonfunctional-requirements.md)

**未確定の内容**:
- エラー・警告・ヒントのフォーマット設計（Rust 風 / rustc 風 の詳細エラーが理想）
- カラー出力の仕様
- `--error-format json` のような機械可読フォーマット
- Minecraft 固有エラー（座標型混合、maxCommandChainLength超過予測等）の専用メッセージ

---

### OPEN-004 ❓ リリースビルドのファイル圧縮仕様

**場所**: [requirements/05-build-system.md](requirements/05-build-system.md)

**未確定の内容**:
- `moist build --release` でのマングリング短縮以外の最適化内容
- 出力 `.mcfunction` のコメント除去・空行除去の仕様
- 複数の .mcfunction を `schedule` で連結する際のファイル数削減戦略
- `--profile` フラグによる複数ビルドプロファイルのサポート

---

### OPEN-005 ✅ マクロ内 `mcasm` ブロックでの物理レジスタ衝突回避

**解決**: `clobbers: [#R0, #R1]` 構文を採用。未申告時は全 Caller-saved (#R0〜#R7) を退避する保守的デフォルト。
詳細: [moist/12-macros.md#125-マクロ内-mcasm-ブロックのレジスタ衝突回避](moist/12-macros.md)

---

### OPEN-006 ⚠️ 文字列操作の IR レベルサポート

**場所**: [moist/03-type-system.md](moist/03-type-system.md), [mcasm/04-instruction-set.md](mcasm/04-instruction-set.md)

**問題**:
- Minecraft の `data` コマンドは文字列の結合・検索・置換をネイティブにサポートしない
- `str` / `text` 型に対して `+` 演算子や文字列補間を使いたい場合、
  IR レベルで何らかのエミュレーションが必要

**検討案**:
- TextComponent の JSON 配列連結（`[{"text":"a"},{"text":"b"}]`）で結合を擬似実現
- 文字列をバイト配列 (`i32[]`) として扱い、各文字を整数で管理（実用性が低い）
- 文字列操作は `std::text` に限定し、任意文字列連結はサポートしない

---

### OPEN-007 ✅ ユーザー定義ジェネリクス（型パラメータ）

**解決**: ユーザー定義ジェネリクス対応。実装戦略は**Monomorphization（単相化）**。`@entity T`(L2) と `&T`(L3) は別の具体型として展開される。
詳細: [moist/03-type-system.md#311-ジェネリクス型パラメータ](moist/03-type-system.md)

---

### OPEN-008 ✅ `unsafe` ブロック内の許可操作の範囲

**解決**: Rust モデルに準拠。`mcasm {}` は `unsafe {}` で囲む必要あり。`unsafe fn` の呼び出しも `unsafe {}` が必要（伝播は明示的）。unsafe 操作の完全一覧を定義済み。
詳細: [moist/13-low-level-access.md#133-unsafe-ブロック](moist/13-low-level-access.md)

---

### OPEN-009 ✅ `async fn` の複数プレイヤー並列実行の完全仕様

**解決**: **Scoreboardカウンタ方式**を採用。Objective `mcasm_ctx` 上の `#NEXT_CTX_ID` をインクリメントして整数IDを発行。コンテキストデータは `storage mcasm:memory contexts."<ID>"` に格納し、完了時に削除。IDは使い捨て（再利用なし）。
詳細: [mcasm/07-parallel-execution.md#74-複数プレイヤーの並列非同期](mcasm/07-parallel-execution.md)

---

## ISSUE: 技術的課題

### ISSUE-001 ⚠️ NBT Tax（L3 アクセスの実行コスト）

**深刻度**: 高

**内容**: マクロ経由の `GETF` / `SETF` など、L3 (NBT Storage) アクセスを伴う命令は
`data` コマンドの呼び出しを生成する。大量のオブジェクトを毎チック処理する場合、
MSPT (Milliseconds Per Tick) が急増する。

**対策**: Write-back キャッシュ戦略（定義済み）、L2 昇格、`atomic` 修飾子による L1 強制。
ただし、どの程度の規模で問題が顕在化するかのベンチマークが未実施。

---

### ISSUE-002 ⚠️ ヒープ断片化・肥大化

**深刻度**: 中

**内容**: `mcasm:memory .heap.objects[]` リストは `data remove` による要素削除が
インデックスズレを引き起こすため禁止。`{__free__:1b}` マーカーで上書きするため、
ヒープが肥大化し続ける。

**対策**: 仮想アドレス方式・世代別管理・バックグラウンドコンパクション（設計済みだが実装未着手）。

---

### ISSUE-003 ⚠️ `maxCommandChainLength` 超過

**深刻度**: 中

**内容**: Minecraft のデフォルト設定では、1チック内に実行できるコマンド数が 65536 に制限される。
深い再帰や巨大なループで停止する可能性がある。

**対策**: 自動 `schedule` 挿入によるサスペンド機能（方針定義済み）。
具体的にどのタイミングで挿入するかの閾値・検出ロジックが未確定。

---

### ISSUE-004 ⚠️ デバッグの困難さ

**深刻度**: 中

**内容**: 生成される `.mcfunction` は大量かつマングリングされた名前を持ち、
人間が直接読むことが困難。エラー発生時にどの Moist ソース行に対応するか追跡できない。

**対策案**:
- スタックトレース表示機能（`TRACE` 命令の活用）
- ソースマップ（`.loc` メタデータ）による Moist ソース行への逆引き
- 開発ビルドでのコメント埋め込み（`# From: spell.moist:42`）

---

### ISSUE-005 🔄 `ALLOC` でのメモリ不足 Panic

**深刻度**: 低

**内容**: `ALLOC` でヒープがフルになった場合の安全な Panic 実装が未定義。
エラーセットで `OutOfMemory` を定義するか、ハードクラッシュを許容するかを決める必要がある。

---

### ISSUE-006 ✅ ポインタの L2/L3 判別

**解決**: 型システムレベルで静的分離。`@entity T`(L2) と `&T`(L3) を別の型として区別し、コンパイル時に解決。実行時コストゼロ。
詳細: [moist/03-type-system.md#39-ポインタ参照](moist/03-type-system.md)

---

## 変更履歴

| 日付 | 変更 |
|------|------|
| 2026-04-08 | 初版作成（talk_history.md の議論内容を整理） |
