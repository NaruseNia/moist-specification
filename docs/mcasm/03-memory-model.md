# McAsm Pro IR 仕様 — 第3章: メモリモデル（3層記憶階層）

← [レジスタ](02-registers.md) | 次 → [命令セット](04-instruction-set.md)

---

## 3.1 階層概要

| 階層 | Minecraft 実体 | 用途 | 速度 | データ型 |
|------|---------------|------|------|---------|
| **L1 Register** | Scoreboard `#R0`〜`#R15` | 演算・ループカウンタ | 最速 | 32bit 整数のみ |
| **L2 Entity** | Marker Entity Scoreboard / NBT | 並列処理・エンティティ随伴データ | 高速 | 整数 + NBT |
| **L3 Storage** | NBT Storage `mcasm:memory` | 永続データ・大規模構造体・配列 | 低速 | 任意 NBT |

## 3.2 NBT Storage メモリマップ

`storage mcasm:memory` の論理構造:

```
mcasm:memory
├── .static             # グローバル変数・定数
├── .stack[]            # スタックフレーム配列
│   └── [n]
│       ├── ret_id      # 戻り先関数 ID（ディスパッチャ用）
│       ├── saved_regs  # 退避されたレジスタ（Callee-saved）
│       └── locals      # ローカル変数のスピル領域
└── .heap
    ├── objects[]       # オブジェクト実体配列
    ├── free_stack[]    # 解放済みインデックスの再利用プール
    └── （next_idx は Scoreboard #HEAP_NEXT で管理）
```

## 3.3 ストレージ配置ヒント

コンパイラは Moist の型修飾子に従ってデータを配置:

| 修飾子 | 配置先 | 効果 |
|--------|-------|------|
| `atomic` | L1 Scoreboard | Scoreboard に強制配置。最高速 |
| `volatile` | L2 Entity | レジスタキャッシュ禁止 |
| `persistent` | L3 NBT Storage | ワールド保存で永続化 |
| (なし) | 自動 | 使用頻度・型に応じて最適配置 |

## 3.4 Write-back キャッシュ戦略

- 関数開始時: オブジェクトフィールドを `LOAD_CACHE` で L1 (Scoreboard) に引き込む
- 関数内部: L1 で高速演算
- 関数終了時: `FLUSH_CACHE` で NBT に一括書き戻し

これにより L3 (NBT) アクセス回数を最小化する。
