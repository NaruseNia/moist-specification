# Moist 言語仕様 — 第8章: エンティティシステム

← [非同期処理](07-async.md) | 次 → [イベントシステム](09-event-system.md)

---

## 8.1 エンティティ定義

`entity` キーワードでカスタムエンティティ型を定義する。

```moist
entity CustomZombie zombie {
    var timer: i32;
    persistent var inventory: Array<Item>;

    #[event(tick)]
    fn on_tick(mut self) {
        self.timer += 1;
        if self.timer > 100 {
            self.explode();
        }
    }

    fn explode(mut self) {
        / summon tnt {self.pos}
        kill @s;
    }
}
```

**構文**: `entity <名前> <基底エンティティ> { ... }`

基底エンティティには Minecraft のエンティティ型（`zombie`, `skeleton`, `creeper` 等）を指定する。

## 8.2 フィールドのストレージ配置

コンパイラはフィールドの型と修飾子に応じて自動的に適切なストレージ階層に配置する:

| フィールド例 | 自動配置先 | 理由 |
|------------|-----------|------|
| `var phase: i32` | L2 (Entity Scoreboard) | 頻繁に更新される整数 |
| `persistent var data: SaveData` | L3 (NBT Storage) | `persistent` 修飾子 |
| `atomic var hp: i32` | L1 (Scoreboard) | `atomic` 修飾子で最速保証 |

## 8.3 動的型キャスト

エンティティを特定の型にキャストする:

```moist
if let Some(boss) = entity.as::<MagicZombie>() {
    boss.special_attack();
}
```

内部的にタグチェック（`tag=<TypeName>` 等）で型を確認する。

## 8.4 VTable とポリモーフィズム

異なるエンティティ型に対して統一的にメソッドを呼び出す仕組み。

- 各オブジェクトのフィールド先頭に `vtable_id` を保持
- `INVOKE %obj_ref, #method_id` 命令でディスパッチャ経由の動的ディスパッチ

```moist
// Boss インターフェース相当
fn attack_all_bosses(bosses: &[entity]) {
    for bosses |b| {
        b.attack();  // 実際の型に応じたメソッドが呼ばれる
    }
}
```

## 8.5 エンティティ参照型

`entity` 型は UUID を内部で保持するエンティティへの参照。

```moist
fn get_nearest_enemy() -> Option<entity> { ... }

let target = get_nearest_enemy() orelse { return; };
// target を使用...
```
