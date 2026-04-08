# McAsm Pro IR 仕様 — 第10章: ネームマングリング

← [mcfunction 変換](09-codegen.md) | [インデックスへ](../README.md)

---

## 10.1 フォーマット

```
m$<namespace>$<module>$<local_name>_<hash>
```

| フィールド | 説明 |
|-----------|------|
| `m$` | Moist コンパイラ生成の識別プレフィックス |
| `<namespace>` | moist.toml の namespace |
| `<module>` | ソースファイル名 / モジュール名 |
| `<local_name>` | 関数名・変数名 |
| `<hash>` | 衝突回避の短いハッシュ |

## 10.2 ビルドモード別

| モード | 例 | 説明 |
|--------|---|------|
| 開発 (debug) | `magic_fireball_energy` | 可読性優先 |
| リリース (`--release`) | `m$a8_e` | 最短化されたマングリング |

開発ビルドではソースの名前をそのまま使用することで、生成された `.mcfunction` を人間が読みやすくする。

## 10.3 マクロ内の衛生性保証

`$local_` プレフィックスで宣言された変数は、展開ごとにユニーク名に自動置換:

```
$local_tmp → __mcasm_tmp_42__
$local_i   → __mcasm_i_43__
```

衝突がないことを保証するため、コンパイラ内でインクリメントするカウンタを使用。

## 10.4 mcfunction ファイル名の衝突回避

同名の関数が複数のモジュールに存在する場合、ハッシュで区別:

```
# モジュール A の attack 関数
functions/m_ns_moduleA_attack_a1b2.mcfunction

# モジュール B の attack 関数  
functions/m_ns_moduleB_attack_c3d4.mcfunction
```
