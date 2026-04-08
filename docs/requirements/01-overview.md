# 要件定義書 — 第1章: プロジェクト概要

← [インデックスへ](../README.md) | 次 → [システム構成](02-system-architecture.md)

---

## 1.1 目的

Minecraft Java Edition のデータパック開発において、mcfunction の低レベルさと保守困難さを解消するため、型安全で高水準なプログラミング言語 **Moist** と、その中間表現 **McAsm Pro** を開発する。

## 1.2 スコープ

| 対象 | 説明 |
|------|------|
| Moist 言語 | Rust/Zig ライクな高水準言語。ソースファイル拡張子 `.moist` |
| McAsm Pro IR | アセンブリライクな中間表現。コンパイラ内部で使用 |
| Moist コンパイラ | `.moist` → McAsm Pro IR → `.mcfunction` の変換器 |
| moist CLI | `cargo` 相当のビルド・プロジェクト管理ツール |
| 標準ライブラリ (std) | 数学・ワールド操作・エンティティ管理等の共通機能 |

## 1.3 ターゲットプラットフォーム

- **Minecraft Java Edition 1.20.2+** (マクロ機能 `function ... with storage` が必須)
- **Minecraft Java Edition 1.21+** (Data Components の完全サポート)

## 1.4 設計思想

```
LLVM アナロジー:
  Clang        →  Moist Compiler (フロントエンド)
  LLVM IR      →  McAsm Pro (中間表現)
  Machine Code →  .mcfunction (出力)
```

## 1.5 設計原則

1. **型安全**: Minecraft の制約（座標系の混合、エンティティ生存等）をコンパイル時に保証
2. **ゼロコスト抽象化**: 高水準構文が最適な mcfunction に変換される
3. **段階的エスケープハッチ**: 低レイヤーへ降りる手段を常に用意する
