# Moist 言語仕様 — 第7章: 非同期処理

← [制御フロー](06-control-flow.md) | 次 → [エンティティシステム](08-entity-system.md)

---

## 7.1 概要

Minecraft のチック単位の実行モデルに合わせた非同期処理機構。
`async fn` + `sleep` による「関数の瞬間冷凍・解凍」パターンを採用。

## 7.2 async fn

`async` を付けた関数は「中断可能なステートマシン」としてコンパイルされる。

```moist
async fn cast_spell(mut self) {
    self.state = Casting;
    sleep 20t;              // 1秒後に再開（変数を NBT に自動退避）
    self.state = Active;
    apply_effect();
    sleep 60t;              // 3秒後に再開
    self.state = Cooldown;
}
```

### コンパイル結果

関数は複数のパートに自動分割される:

```
cast_spell_part1.mcfunction   ← 最初の sleep まで
    → schedule cast_spell_resume_20t 20t

cast_spell_resume_20t.mcfunction   ← sleep 20t 後に実行
    → schedule cast_spell_resume_80t 60t

cast_spell_resume_80t.mcfunction   ← sleep 60t 後に実行
```

各パートの間で、ローカル変数は NBT Storage に「瞬間冷凍」→「解凍」される。

## 7.3 sleep

`async fn` 内でのみ使用可能な中断点。

```moist
sleep 20t;   // 20チック（1秒）後に再開
sleep 1t;    // 次チックで再開
```

**処理フロー**:
1. ローカル変数・必要なレジスタ状態を NBT Storage に退避
2. `schedule function <next_part> 20t` を発行
3. 現在の関数は終了（チックを返す）
4. 20チック後、次パートが実行。NBT から変数を復元して処理を継続

## 7.4 timeline ブロック

演出・スキル向けの宣言的スケジューリング構文。複数の `sleep` を連鎖させるより可読性が高い。

```moist
async fn skill_effect(pos: abspos) {
    timeline {
        0t => {
            spawn_particles(pos);
        },
        10t => {
            play_sound(pos);
        },
        20t => {
            apply_damage(pos);
        },
        30t => {
            cleanup(pos);
        },
    }
}
```

コンパイラが各タイムポイントを `schedule` 命令列に自動分解する。

## 7.5 タスク管理

タスクハンドルを返す非同期起動。キャンセルが可能。

```moist
// タスク起動
let t = task::spawn(cast_spell());

// 途中キャンセル（詠唱中断等）
t.cancel();
```

## 7.6 エンティティ安全性

`async fn` 内の `self`（entity）は「生存確認付きポインタ」として扱われる。

`sleep` 後の再開時にエンティティが消滅していた場合、自動的にアーリーリターンする。
手動で生存確認コードを書く必要はない。

```moist
async fn boss_sequence(mut self) {
    sleep 100t;
    // ↑ この間にエンティティが死んでいたら、ここから先は実行されない
    self.phase = 2;  // 安全にアクセスできる
}
```

## 7.7 並列コンテキスト

複数プレイヤーが同じ `async fn` を同時に実行する場合、
各実行は一意のコンテキスト ID で隔離される（詳細は [design-todo.md の OPEN-009](../design-todo.md#open-009) を参照）。
