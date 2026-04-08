# McAsm Pro IR 仕様 — 第1章: アーキテクチャ概要

← [インデックスへ](../README.md) | 次 → [レジスタ](02-registers.md)

---

## 1.1 概要

McAsm Pro は Moist コンパイラが出力する中間表現 (IR) であり、Minecraft の mcfunction にトランスパイルされるアセンブリライクな低レイヤー言語。LLVM IR に相当する役割を担う。

**ターゲット**: Minecraft Java Edition 1.20.2+ (`function ... with storage` マクロ機能必須)

## 1.2 抽象マシンモデル

| コンポーネント | Minecraft 実体 | 役割 |
|--------------|---------------|------|
| 整数レジスタ (GPR) | Scoreboard 仮想プレイヤー | 高速な整数演算 |
| 浮動小数点レジスタ (FPR) | NBT Storage (double) | スケーリング付き擬似浮動小数点演算 |
| メモリ | NBT Storage `mcasm:memory` | データ永続化・大規模構造体 |
| スタック | NBT リスト構造 | 関数フレーム・ローカル変数 |
| ヒープ | NBT リスト構造 | 動的オブジェクト管理 |
| プログラムカウンタ | `function` 命令の実行順 | 制御フロー |

**設計原則**: `1 McAsm Pro 命令 = 1〜数個の mcfunction コマンド`

## 1.3 コンパイルパイプラインにおける位置づけ

```
Moist ソース (.moist)
    ↓ Moist Compiler（フロントエンド）
McAsm Pro IR  ← ここ
    ↓ McAsm Pro バックエンド（最適化・コード生成）
.mcfunction ファイル群
```

LLVM の例えで言うと:
- **Moist** = Clang（フロントエンド言語）
- **McAsm Pro** = LLVM IR（中間表現）
- **.mcfunction** = Machine Code（出力）
