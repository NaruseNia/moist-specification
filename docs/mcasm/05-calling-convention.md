# McAsm Pro IR 仕様 — 第5章: 呼び出し規約

← [命令セット](04-instruction-set.md) | 次 → [ヒープ管理](06-heap-management.md)

---

## 5.1 関数呼び出しフロー

```
CALL func:
  1. Caller-saved レジスタ (#R0〜#R7) を必要に応じてスタックに退避
  2. 引数をレジスタまたはスタックに配置
  3. 戻り先 ID (ret_id) をスタックフレームに PUSH
  4. function <func>.mcfunction を実行

func 本体:
  1. Callee-saved レジスタ (#R8〜#R15) のうち使用するものをスタックに退避
  2. #SP, #BP を更新してスタックフレームを確立
  3. 処理実行
  4. 戻り値を #RV（または .last_return）に格納
  5. Callee-saved レジスタを復元
  6. RET で復帰

RET:
  1. スタックから ret_id を POP
  2. dispatcher.mcfunction で ret_id に対応する戻り先へジャンプ
```

## 5.2 ディスパッチャ

スタックの `ret_id` に基づいて戻り先関数を選択する:

```mcfunction
# dispatcher.mcfunction
execute if score #RET_ID mcasm matches 1 run function ns:ret_1
execute if score #RET_ID mcasm matches 2 run function ns:ret_2
execute if score #RET_ID mcasm matches 3 run function ns:ret_3
# ...
```

`execute if` を使うため、`maxCommandChainLength` の制約に注意。
大量の関数がある場合は二分探索ツリー方式のディスパッチャを生成する。

## 5.3 戻り値の受け渡し

| 戻り値の型 | 受け渡し方法 |
|-----------|-----------| 
| `i32`, `bool` 等プリミティブ | `#RV` レジスタ |
| 構造体 / 複合型 | `mcasm:heap .last_return` への書き込み |
| エラー情報 | `#ERR_ID` レジスタ (0 = 成功、非0 = エラーコード) |

## 5.4 引数渡し

| 引数番号 | レジスタ |
|---------|---------|
| 第1引数 | `#R0` |
| 第2引数 | `#R1` |
| 第3引数 | `#R2` |
| 第4引数以降 | スタック経由 |

## 5.5 スタックフレーム構造

```
mcasm:memory .stack[n]:
  {
    ret_id:    <int>,    // 戻り先ディスパッチャのID
    saved_r8:  <int>,    // Callee-saved レジスタ
    saved_r9:  <int>,
    ...
    local_0:   <value>,  // ローカル変数のスピル
    local_1:   <value>,
    ...
  }
```
