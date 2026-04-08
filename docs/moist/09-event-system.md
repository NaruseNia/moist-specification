# Moist 言語仕様 — 第9章: イベントシステム

← [エンティティシステム](08-entity-system.md) | 次 → [エラーハンドリング](10-error-handling.md)

---

## 9.1 概要

アトリビュート `#[event(...)]` をつけることで、Minecraft のイベントに関数を登録できる。
コンパイラが `tags/functions/`, `advancements/` 等を自動生成する。

## 9.2 ライフサイクルイベント

```moist
#[event(load)]
fn on_load() {
    // ワールドロード時に実行
    // → load.json に自動登録
}

#[event(tick)]
fn on_tick() {
    // 毎チック実行
    // → tick.json に自動登録
}
```

### 実行順序制御

```moist
#[event(load, priority = 10)]
fn on_load_late() {
    // priority が大きいほど後に実行
}
```

## 9.3 初期化イベント

```moist
#[event(init)]
fn on_init() {
    // 初回のみ実行
    // タグチェック方式（tag=!mcasm.init）で実装
}
```

データパックがリロードされても、初回インストール時のみ実行される処理に使用。

## 9.4 プレイヤーインタラクション

```moist
const ICE_WAND = comptime item!(minecraft:iron_sword [
    minecraft:custom_data = { is_skill_weapon: 1b },
]);

#[event(player_interact, item = ICE_WAND)]
fn on_use_wand() {
    // ICE_WAND を右クリックしたときに実行
    // → Advancement を自動生成してトリガー
}
```

## 9.5 エンティティイベント

エンティティ定義内でのイベント:

```moist
entity Boss zombie {
    #[event(tick)]
    fn on_tick(mut self) {
        // エンティティコンテキスト (@s) で実行
        // マスターディスパッチャを介して全ボスに適用
    }

    #[event(on_hurt)]
    fn on_damaged(mut self) {
        // ダメージを受けたとき
    }
}
```

`#[event(tick)]` on entity はマスターディスパッチャを生成し、
`execute as @e[type=zombie, tag=Boss]` で全ボスエンティティに適用される。

## 9.6 カスタムイベント (Pub/Sub)

```moist
// イベント発行
EMIT("spell_cast", { caster: @s, spell: "fireball" });

// イベント購読
.listen("spell_cast") |event| {
    log!("Spell cast: {}", event.spell);
}
```

## 9.7 コンパイル出力

| イベント | 生成されるファイル |
|---------|-----------------|
| `#[event(load)]` | `tags/functions/load.json` へ登録 |
| `#[event(tick)]` | `tags/functions/tick.json` へ登録 |
| `#[event(player_interact, ...)]` | `advancements/<name>.json` 自動生成 |
| `#[event(init)]` | `load.json` + タグチェック付き関数 |
