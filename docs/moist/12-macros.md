# Moist 言語仕様 — 第12章: マクロシステム

← [パターンマッチング](11-pattern-matching.md) | 次 → [低レイヤーアクセス](13-low-level-access.md)

---

## 12.1 ユーザー定義マクロ

`macro` キーワードでコード生成マクロを定義する。展開は AST レベルのトークン置換（プリプロセッサ的）。

```moist
macro repeat_n($count:lit, $body:block) {
    for $local_i in 0..$count {
        $body
    }
}

// 使用
repeat_n(5, {
    spawn_particle();
});
```

## 12.2 引数型シジル

| シジル | 説明 |
|--------|------|
| `$id` | 識別子 |
| `$expr` | 式 |
| `$block` | コードブロック `{ ... }` |
| `$lit` | リテラル値 |

## 12.3 衛生性 (Hygiene)

マクロ内の一時変数は `$local_` プレフィックスで宣言する。呼び出しごとにユニーク名に自動置換されるため、呼び出し元の変数名と衝突しない。

```moist
macro safe_add($a:expr, $b:expr) {
    let $local_tmp = $a;
    $local_tmp + $b
}

// 展開後:
let __mcasm_tmp_42__ = a;
__mcasm_tmp_42__ + b
```

## 12.4 標準マクロ (`std::prelude`)

`std::prelude` に含まれ、インポートなしで使用できる:

| マクロ | 説明 |
|--------|------|
| `msg!(text)` | プレイヤーへチャットメッセージ送信 |
| `action!(text)` | アクションバーに表示 |
| `error!(text)` | 赤色エラーメッセージ表示 |
| `damage!(amount, type)` | ダメージ適用 |
| `knockback!(x, y, z)` | ノックバック適用 |
| `kill_effect!()` | 死亡エフェクト再生 |
| `log!(text)` | デバッグログ出力 |
| `mark!()` | デバッグ用マーカー設置 |
| `here!()` | 現在位置をログ |
| `chance!(percent)` | N% の確率で true を返す |
| `once!(block)` | 一度だけ実行 |

これらは内部的に `macro` キーワードを使った通常の Moist マクロとして実装される。

## 12.5 未確定事項

> ⚠️ マクロ内 `mcasm` ブロックでの物理レジスタ衝突回避は未設計。
> 詳細は [design-todo.md の OPEN-005](../design-todo.md#open-005) を参照。
