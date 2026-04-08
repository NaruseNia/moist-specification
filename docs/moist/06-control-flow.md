# Moist 言語仕様 — 第6章: 制御フロー

← [関数](05-functions.md) | 次 → [非同期処理](07-async.md)

---

## 6.1 条件分岐 (if / else)

```moist
if health < 10 {
    // 瀕死処理
} else if health < 50 {
    // 低体力処理
} else {
    // 通常処理
}
```

**mcfunction への変換**: `execute if score ... run function` に変換される。
短い分岐は直列化、複雑な分岐は別関数に分割。

## 6.2 範囲ループ (for)

```moist
for i in 0..10 {
    // i = 0, 1, ..., 9
}
```

末尾再帰関数に変換。TCO (末尾再帰最適化) により Scoreboard ループとして展開される。

## 6.3 条件ループ (while)

```moist
while condition {
    // condition が真の間繰り返す
}
```

末尾再帰関数に変換。

## 6.4 セレクタループ

Zig スタイルのペイロードキャプチャで全マッチエンティティを処理:

```moist
for (@e[type=zombie]) |z| {
    // z は各ゾンビエンティティのコンテキスト
}
```

**mcfunction への変換**: `execute as @e[type=zombie] run function <handler>` に展開。

### 型安全バリアント

```moist
foreach (z: CustomZombie in @e[type=zombie, tag=custom]) {
    z.on_tick();
}
```

型が指定された場合、コンパイラがタグ・型の整合性を静的検証する。

## 6.5 break

ループからの早期脱出:

```moist
for i in 0..100 {
    if found {
        break;
    }
}
```

## 6.6 変換規則まとめ

| Moist 構文 | mcfunction 実体 |
|-----------|----------------|
| `if / else` | `execute if / unless score` |
| `while (cond)` | 末尾再帰関数 |
| `for i in 0..N` | 末尾再帰関数 (TCO) |
| `for (@e[...]) \|z\|` | `execute as @e[...] run function` |
| `break` | フラグ Scoreboard による早期終了 |
