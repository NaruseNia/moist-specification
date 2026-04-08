# Moist 言語仕様 — 第17章: 型修飾子

← [リテラルと DSL](16-literals-dsl.md) | 次 → [標準ライブラリ概要](18-stdlib-overview.md)

---

## 17.1 概要

型修飾子はコンパイラに変数のストレージ配置と最適化ヒントを与えるキーワード。

## 17.2 修飾子一覧

| キーワード | 強制配置先 | 効果 |
|-----------|-----------|------|
| `atomic` | L1 (Scoreboard) | 最速。数値のみ。並列時の競合回避最適化 |
| `volatile` | L2 (Entity) | レジスタキャッシュ禁止。毎回ソースから読み書き |
| `persistent` | L3 (NBT Storage) | 永続化。ワールド保存時に必ず書き出し |
| `readonly` | (コンパイル時) | コンパイル時に定数展開 |

## 17.3 使用例

```moist
entity Boss zombie {
    atomic var phase: i32;             // L1 強制配置（最高速）
    volatile var motion_y: f32;        // キャッシュ禁止（毎チック変わる）
    persistent var save_data: SaveData; // L3 強制配置（ワールド保存）
    readonly var max_hp: i32 = 1000;   // 定数展開
}
```

## 17.4 デフォルト配置

修飾子なしの場合、コンパイラが以下のルールで自動配置:

| 条件 | 自動配置先 |
|------|-----------|
| `i32` / `bool` でアクセス頻度が高い | L1 (Scoreboard) |
| エンティティのフィールドで頻繁に更新 | L2 (Entity Scoreboard) |
| 複合型 / 配列 / 永続が必要 | L3 (NBT Storage) |

## 17.5 ストレージ階層と速度

| 階層 | 実体 | 速度 | 制約 |
|------|------|------|------|
| L1 | Scoreboard | 最速 | 32bit 整数のみ |
| L2 | Marker Entity NBT / Scoreboard | 高速 | エンティティが必要 |
| L3 | NBT Storage | 低速 | 任意の NBT 型 |
