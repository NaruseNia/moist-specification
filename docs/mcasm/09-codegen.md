# McAsm Pro IR 仕様 — 第9章: mcfunction 変換規則

← [最適化](08-optimization.md) | 次 → [ネームマングリング](10-name-mangling.md)

---

## 9.1 ラベル → ファイル分割

各ラベルは独立した `.mcfunction` ファイルとして出力される:

```
MAIN:        → <namespace>/functions/main.mcfunction
LOOP:        → <namespace>/functions/loop.mcfunction
BOSS_FIGHT:  → <namespace>/functions/boss_fight.mcfunction
```

## 9.2 整数演算の変換

```asm
ADD #R0, #R1
```
```mcfunction
scoreboard players operation #R0 mcasm += #R1 mcasm
```

```asm
ADDI #R0, 5
```
```mcfunction
scoreboard players add #R0 mcasm 5
```

## 9.3 条件分岐の変換

```asm
CMP #R0, #R1
JE EQUAL_LABEL
```
```mcfunction
execute if score #R0 mcasm = #R1 mcasm run function ns:equal_label
```

## 9.4 NBT アクセスの変換 (マクロ使用)

```asm
GETF %dest, %obj, field_name
```

変換後（マクロ利用）:
```mcfunction
# getf_impl.mcfunction  ← マクロテンプレート
$data modify storage mcasm:tmp value set from storage mcasm:memory .heap.objects[$(index)].$(field)
execute store result score #dest mcasm run data get storage mcasm:tmp value 1
```

```mcfunction
# 呼び出し側
data modify storage mcasm:args index set value <obj_index>
data modify storage mcasm:args field set value "field_name"
function ns:getf_impl with storage mcasm:args
```

## 9.5 非同期関数の分割

```moist
async fn cast_spell() {
    // part 1
    sleep 20t;
    // part 2
    sleep 60t;
    // part 3
}
```

出力:
```
functions/cast_spell_part1.mcfunction   ← 最初の sleep まで
functions/cast_spell_resume_20t.mcfunction  ← sleep 20t 後
functions/cast_spell_resume_80t.mcfunction  ← sleep 60t 後（累積80t）
```

## 9.6 出力ディレクトリ構造

```
build/
├── data/
│   └── <namespace>/
│       ├── functions/              # .mcfunction ファイル群
│       │   ├── main.mcfunction
│       │   ├── dispatcher.mcfunction
│       │   ├── boss_tick.mcfunction
│       │   └── ...
│       ├── tags/
│       │   └── functions/
│       │       ├── tick.json       # 毎チック実行関数リスト
│       │       └── load.json       # ロード時実行関数リスト
│       ├── advancements/           # イベントトリガー用
│       │   └── player_interact/
│       │       └── use_wand.json
│       └── item_modifiers/         # Data Components 操作用
└── resourcepack/                   # リソースパック連携（将来）
```
