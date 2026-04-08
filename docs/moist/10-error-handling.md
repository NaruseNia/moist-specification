# Moist 言語仕様 — 第10章: エラーハンドリング

← [イベントシステム](09-event-system.md) | 次 → [パターンマッチング](11-pattern-matching.md)

---

## 10.1 概要

Zig スタイルのエラーセットを採用。エラーを値として扱い、型システムで強制的にハンドリングさせる。

## 10.2 エラーセット定義

```moist
const MagicError = error {
    OutOfMana,
    TargetNotFound,
    ChunkUnloaded,
};
```

エラーセットは名前付きエラーの集合。整数 ID として内部表現される。

## 10.3 エラーを返す関数

戻り値型に `エラーセット名!型` を使用:

```moist
fn cast_spell(target: entity) MagicError!void {
    if mana < 10 {
        return error.OutOfMana;
    }
    if !is_loaded(target.pos) {
        return error.ChunkUnloaded;
    }
    // 詠唱処理
}
```

`void` はエラーのみ返し、成功時は値を返さないことを示す。

## 10.4 try — エラーの伝播

`try` はエラー発生時に呼び出し元へ即座にエラーを伝播する:

```moist
fn combo_skill() MagicError!void {
    try cast_spell(target1);  // エラーなら即 return
    try cast_spell(target2);
    // ここまで来たら両方成功
}
```

## 10.5 catch — エラーのハンドリング

エラーをその場でキャッチして処理する:

```moist
cast_spell(target) catch |err| {
    match err {
        error.OutOfMana => {
            msg!("マナが足りません！");
        },
        error.TargetNotFound => {
            msg!("ターゲットが見つかりません。");
        },
        error.ChunkUnloaded => {
            // チャンクがロードされるまで待機
            sleep 20t;
        },
    }
};
```

## 10.6 内部実装

コンパイラが `#ERR_ID` レジスタ (0 = 成功) によるチェックを自動挿入する:

```mcfunction
# try 展開例
function namespace:cast_spell
execute if score #ERR_ID mcasm matches 1.. run return 1
```

## 10.7 Minecraft 固有エラー

標準ライブラリが定義するエラーセットの例:

```moist
const WorldError = error {
    ChunkUnloaded,
    EntityNotFound,
    OutOfBounds,
};
```
