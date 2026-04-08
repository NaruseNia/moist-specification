# Moist 言語仕様 — 第1章: 概要とアーキテクチャ

← [インデックスへ](../README.md) | 次 → [字句構造](02-lexical.md)

---

## 1.1 概要

**Moist** は Minecraft Java Edition の mcfunction にトランスパイルされる高水準プログラミング言語である。Rust/Zig の構文・意味論を基盤とし、Minecraft 固有のドメイン（座標、エンティティ、NBT）を第一級市民として扱う。

**ターゲット**:
- Minecraft Java Edition **1.20.2+** (マクロ機能 `function ... with storage` が必須)
- Minecraft Java Edition **1.21+** (Data Components の完全サポート)

## 1.2 コンパイルパイプライン

```
Moist ソース (.moist)
    |
    v
[ Moist Compiler ]
    | パーサ -> AST -> 型チェック -> コード生成
    v
McAsm Pro IR (中間表現)
    |
    v
[ McAsm Pro バックエンド ]
    | レジスタ割り当て -> 最適化 -> コード出力
    v
.mcfunction ファイル群 + tags/ + advancements/ + item_modifiers/
```

LLVM における `Clang -> LLVM IR -> Machine Code` と同等の構造。

## 1.3 設計原則

### Minecraft 制約の型安全な抽象化

座標系の混合禁止、エンティティの生存確認等をコンパイル時に保証する。
例: `abspos + eyepos` はコンパイルエラーとなる（Minecraft の座標系混合不可制約に準拠）。

### ゼロコスト抽象化

高水準構文がそのまま最適な mcfunction に変換される。抽象化のためのランタイムコストを最小化する。

### 段階的エスケープハッチ

`mcasm` ブロック、`/` 生コマンド、`unsafe` ブロックで必要に応じて低レイヤーへ降りられる。
高水準コードで書けないケースをゼロにする。
