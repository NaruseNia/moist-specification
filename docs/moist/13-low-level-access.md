# Moist 言語仕様 — 第13章: 低レイヤーアクセス

← [マクロシステム](12-macros.md) | 次 → [モジュールシステム](14-modules.md)

---

## 13.1 インライン McAsm

`mcasm { }` ブロックで McAsm Pro IR 命令を直接記述できる。

```moist
fn double_and_get(val: i32) -> i32 {
    let result: i32;
    mcasm {
        "MOV #R0, {val}"
        "MUL #R0, 2"
        "MOV {result}, #R0"
        : [val] "r"
        : [result] "r"
    }
    result
}
```

**注意**: `mcasm` ブロックは暗黙的に `unsafe` として扱われる。

### volatile mcasm

最適化による命令の並び替えを禁止:

```moist
volatile mcasm {
    "FENCE"
    "STS mcasm:memory.counter, #R0, 1"
}
```

## 13.2 生 Minecraft コマンド

行頭 `/` プレフィックスで Minecraft コマンドを直接出力:

```moist
fn spawn_particles(pos: abspos) {
    / particle flame {pos} 0.5 0.5 0.5 0.01 100
    / playsound minecraft:entity.blaze.shoot block @s {pos}
}
```

変数補間 `{var}` をサポート。補間された値は適切なコマンド形式に自動変換される。

## 13.3 unsafe ブロック

安全性チェックをスキップして、最大の実行効率を得る:

```moist
unsafe {
    // 以下のチェックが無効化される:
    // - NULL ポインタチェック
    // - エンティティ生存確認
    // - 境界値チェック
    // - 型チェック
    let obj = &mut heap.objects[idx];
    obj.hp -= damage;
}
```

`unsafe` ブロックの使用は最小限にとどめ、パフォーマンスクリティカルな箇所に限定すること。

### unsafe が必要な操作の完全一覧

| 操作 | 説明 |
|------|------|
| `mcasm { }` ブロック | インライン McAsm Pro IR の記述 |
| 生 NBT パスへの直接アクセス (`*path` 型) | 型システムを迂回した raw NBT 操作 |
| NULL 参照の逆参照 | `-1` インデックスへのアクセス |
| エンティティ生存確認のスキップ | 解放済みエンティティへのアクセス |
| 境界値チェックのスキップ | 配列の範囲外アクセス |

### unsafe 伝播ルール（Rust モデル準拠）

```moist
// unsafe fn の定義: 関数本体は暗黙的に unsafe コンテキスト
unsafe fn raw_set_hp(idx: i32, val: i32) {
    mcasm { "SETF heap.objects[{idx}].hp, {val}" }  // unsafe ブロック不要
}

// unsafe fn の呼び出し: 呼び出し側が unsafe ブロックで囲む必要がある
fn deal_damage(idx: i32, dmg: i32) {
    // raw_set_hp(idx, 0);  // コンパイルエラー: unsafe ブロックが必要

    unsafe {
        raw_set_hp(idx, 0);  // OK
    }
}

// 呼び出し元も unsafe fn なら囲み不要
unsafe fn kill(idx: i32) {
    raw_set_hp(idx, 0);  // OK（自身が unsafe fn のため）
}
```

**unsafe の伝播は明示的**であり、`unsafe fn` を呼び出すコードは必ず `unsafe` ブロックか `unsafe fn` の中に置かれなければならない。

## 13.4 エスケープハッチの使用方針

| 優先度 | 手段 | 使用場面 |
|--------|------|---------|
| 1 (推奨) | 通常の Moist コード | 常に優先 |
| 2 | `mcasm { }` | IR レベルの細かい制御が必要な場合 |
| 3 | `/ コマンド` | Moist が抽象化していない Minecraft コマンドを使いたい場合 |
| 4 (最終手段) | `unsafe { }` | パフォーマンスのためにチェックを外したい場合 |
