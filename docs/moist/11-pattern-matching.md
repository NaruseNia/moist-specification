# Moist 言語仕様 — 第11章: パターンマッチング

← [エラーハンドリング](10-error-handling.md) | 次 → [マクロシステム](12-macros.md)

---

## 11.1 match 式

`match` は値に対してパターンを照合し、最初にマッチしたアームを実行する。

```moist
match spell_type {
    SpellType::Fire => {
        apply_fire_damage();
    },
    SpellType::Ice => {
        apply_freeze();
    },
    SpellType::Thunder => {
        apply_lightning();
    },
}
```

## 11.2 網羅性チェック

コンパイラが全バリアントの網羅をチェックする。漏れがあればコンパイルエラー。

```moist
// SpellType に Earth が追加されたが match に含まれていない → コンパイルエラー
match spell_type {
    SpellType::Fire   => { ... },
    SpellType::Ice    => { ... },
    // SpellType::Thunder が未処理 → エラー
}
```

### ワイルドカード

```moist
match spell_type {
    SpellType::Fire => { ... },
    _ => { /* それ以外 */ },
}
```

## 11.3 Option のマッチ

```moist
match find_target() {
    Some(t) => { attack(t); },
    None    => { idle(); },
}
```

`if let` 構文も使用可能:

```moist
if let Some(t) = find_target() {
    attack(t);
}
```

## 11.4 Result のマッチ

```moist
match cast_spell(target) {
    Ok(())       => { msg!("詠唱成功！"); },
    Err(e) => {
        match e {
            error.OutOfMana => { msg!("マナ不足"); },
            _               => { msg!("詠唱失敗"); },
        }
    },
}
```

## 11.5 コンパイル結果

enum の `match` は Scoreboard の数値比較によるジャンプテーブルに展開される:

```mcfunction
# match SpellType { Fire=0, Ice=1, Thunder=2 }
execute if score #R0 mcasm matches 0 run function ns:apply_fire_damage
execute if score #R0 mcasm matches 1 run function ns:apply_freeze
execute if score #R0 mcasm matches 2 run function ns:apply_lightning
```
