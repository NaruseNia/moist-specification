# 要件定義書 — 第7章: 制約・前提条件

← [標準ライブラリ](06-stdlib-requirements.md) | 次 → [フェーズ計画](08-phase-plan.md)

---

## 7.1 Minecraft 由来の制約

| 制約 | 影響 | 対策 |
|------|------|------|
| Scoreboard は 32bit 整数のみ | 浮動小数点数を直接扱えない | `f32` を内部的に x1000 固定小数点で実装 |
| NBT Storage のパスを変数で指定不可 | 動的メモリアクセスが困難 | マクロ (`function ... with storage`) で動的パス展開 |
| `data` コマンドは低速 | L3 アクセスが MSPT に影響 | Write-back キャッシュ・L2 昇格で最小化 |
| `maxCommandChainLength` = 65536 | 深い再帰・巨大ループで停止 | 自動 `schedule` 挿入によるサスペンド |
| `execute as @e` でレジスタ競合 | 並列実行時にグローバル Scoreboard 破壊 | `SW_CONTEXT` によるエンティティローカルリマップ |
| `data` 命令の文字列結合が弱い | 文字列操作のサポートが困難 | IR レベルでの文字列連結サポート（将来） |
| 座標系の混合不可（絶対/相対/ローカル） | 異なる座標型を同コマンドで使えない | 型システムでコンパイル時に禁止 |

## 7.2 技術的前提

- Minecraft Java Edition 1.20.2 以降（マクロ機能）が必須
- Minecraft Java Edition 1.21 以降（Data Components 完全サポート時）
- サーバー側でのデータパック実行環境

## 7.3 主要な技術課題

詳細は [design-todo.md](../design-todo.md) を参照。

| 課題 | 深刻度 |
|------|--------|
| NBT Tax（L3 アクセスの実行コスト） | 高 |
| ヒープ断片化・肥大化 | 中 |
| `maxCommandChainLength` 超過 | 中 |
| デバッグの困難さ | 中 |
| 並行実行のレジスタ競合 | 高（対策定義済み） |
