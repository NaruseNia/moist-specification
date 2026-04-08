# McAsm Pro IR 仕様 — 第4章: 命令セット

← [メモリモデル](03-memory-model.md) | 次 → [呼び出し規約](05-calling-convention.md)

---

## 4.1 データ転送命令

| 命令 | オペランド | 説明 | mcfunction 変換例 |
|------|----------|------|------------------|
| `MOV` | `dest, src` | レジスタ間コピー / 即値代入 | `scoreboard players operation #dest mcasm = #src mcasm` |
| `LDS` | `reg, path, scale` | NBT → Scoreboard (スケーリング付き) | `execute store result score #reg mcasm run data get storage ... path scale` |
| `STS` | `path, reg, scale` | Scoreboard → NBT (スケーリング付き) | `execute store result storage ... path double scale run scoreboard players get #reg mcasm` |
| `CPY` | `path1, path2` | NBT → NBT 直接コピー | `data modify storage ... path1 set from storage ... path2` |

## 4.2 算術演算命令

### 整数演算 (Scoreboard Operation)

| 命令 | オペランド | 説明 | mcfunction |
|------|----------|------|-----------|
| `ADD` | `dest, src` | `dest += src` | `scoreboard players operation #dest mcasm += #src mcasm` |
| `SUB` | `dest, src` | `dest -= src` | `scoreboard players operation #dest mcasm -= #src mcasm` |
| `MUL` | `dest, src` | `dest *= src` | `scoreboard players operation #dest mcasm *= #src mcasm` |
| `DIV` | `dest, src` | `dest /= src` (切り捨て) | `scoreboard players operation #dest mcasm /= #src mcasm` |
| `MOD` | `dest, src` | `dest %= src` | `scoreboard players operation #dest mcasm %= #src mcasm` |
| `ADDI` | `dest, imm` | `dest += imm` (即値) | `scoreboard players add #dest mcasm imm` |
| `SUBI` | `dest, imm` | `dest -= imm` (即値) | `scoreboard players remove #dest mcasm imm` |

### 擬似浮動小数点演算 (NBT + マクロ経由)

| 命令 | オペランド | 説明 |
|------|----------|------|
| `ADDF` | `dest, src1, src2` | float 加算 (NBT double 経由) |
| `MULF` | `dest, src1, src2` | float 乗算 (NBT double 経由) |
| `DIVF` | `dest, src1, src2` | float 除算 (NBT double 経由) |
| `FMUL` | `dest, src1, src2, scale` | 高精度乗算 (scale 指定) |
| `DIVS` | `dest, src, path, scale` | スケーリング付き除算 (精度保持) |

`f32` (固定小数点) の演算は内部的に `LDS` / `STS` を組み合わせて NBT の `double` 型を経由する。

## 4.3 比較・制御フロー命令

| 命令 | オペランド | 説明 | mcfunction |
|------|----------|------|-----------|
| `CMP` | `reg1, reg2` | 比較（後続の条件ジャンプ命令で参照） | Scoreboard 比較 |
| `JMP` | `label` | 無条件ジャンプ | `function namespace:label` |
| `JE` | `label` | 等しければジャンプ | `execute if score ... = ... run function` |
| `JNE` | `label` | 等しくなければジャンプ | `execute unless score ... = ... run function` |
| `JL` | `label` | 小さければジャンプ | `execute if score ... < ... run function` |
| `JG` | `label` | 大きければジャンプ | `execute if score ... > ... run function` |
| `JLE` | `label` | 以下ならジャンプ | `execute if score ... <= ... run function` |
| `CALL` | `func, args` | 関数呼び出し | スタックフレーム作成 + `function` |
| `RET` | | 関数復帰 | スタック POP + ディスパッチャ起動 |

## 4.4 オブジェクト操作命令

| 命令 | オペランド | 説明 |
|------|----------|------|
| `ALLOC` | `%dest, type` | ヒープからオブジェクト領域確保。インデックスを返す |
| `FREE` | `%ref` | オブジェクト領域解放（マーカー書き込み + free_stack へ追加） |
| `GETF` | `%dest, %obj, field` | オブジェクトフィールド読み出し（マクロ経由） |
| `SETF` | `%obj, field, %val` | オブジェクトフィールド書き込み |
| `LOAD_CACHE` | `%reg, %obj, field` | NBT → レジスタへキャッシュ読み込み |
| `FLUSH_CACHE` | `%obj, field` | レジスタ → NBT へ書き戻し |
| `LEA` | `%dest, path` | パスのアドレス（インデックス）をロード |
| `LDP` | `%dest, %ptr` | ポインタ経由のロード |
| `STP` | `%ptr, %val` | ポインタ経由のストア |

## 4.5 VTable / 動的ディスパッチ命令

| 命令 | オペランド | 説明 |
|------|----------|------|
| `INVOKE` | `%obj_ref, #method_id` | VTable 経由の動的メソッド呼び出し |

## 4.6 並列実行命令

| 命令 | オペランド | 説明 | mcfunction |
|------|----------|------|-----------|
| `PARALLEL_EXEC` | `selector, func` | 全マッチエンティティで関数実行 | `execute as @e[...] run function` |
| `SW_CONTEXT` | `@s` | 実行コンテキストをエンティティローカルにリマップ | エンティティ固有スコアボード切替 |

## 4.7 スケジューリング命令

| 命令 | オペランド | 説明 | mcfunction |
|------|----------|------|-----------|
| `AFTER` | `ticks, CALL label` | 指定チック後に関数実行（コンテキスト保存付き） | `schedule function ... Nt` |
| `SCHEDULE` | `func, ticks` | シンプルな遅延実行予約 | `schedule function ... Nt` |

## 4.8 組み込み命令 (Intrinsics)

Minecraft 固有操作への直接マップ:

```asm
INTRINSIC @teleport(@s, %pos)   ; テレポート（座標コンテキストタグ付き）
INTRINSIC @particle(type, %pos) ; パーティクル生成
```

## 4.9 デバッグ・バリア命令

| 命令 | 説明 |
|------|------|
| `ASSERT cond` | デバッグアサーション（`-O safe` 時のみ挿入） |
| `TRACE msg` | デバッグトレース出力 |
| `FENCE` | メモリバリア（最適化による命令の並び替えを禁止） |
