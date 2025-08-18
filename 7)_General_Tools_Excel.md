- Excel
  - [Excelで「配色」に迷わない、デフォルトテーマという最適解](https://xtech.nikkei.com/atcl/nxt/column/18/00286/061700367/)

- Excel VBA 構想1
  - 特定のフォルダにある、特定のExcelファイルの、特定のシートを自身のSheet2にコピーする
  - XX列を「YYYY/MM/DD」以降でソートし、Sheet3にコピーする
  - Sheet4以降、項番の番号ごとにSheetを作成する。Sheet名は項番の番号とする。
  - Sheet3の行データを3)で作ったsheetの最終行に追加する。
  - Sheet4以降の各シートで重複を排除する

- 全シートでA1を選択し、倍率100%を指定するマクロ
```
Sub MyTool_1()

Dim ws As Worksheet

For Each ws In Application.ActiveWorkbook.Worksheets

    ws.Activate

    ws.Range("A1").Select

    ActiveWindow.Zoom = 100

Next ws

Application.ActiveWorkbook.Worksheets(1).Activate

MsgBox "以下の処理が完了しました。" + vbCrLf + "  ・全シートのセルA1選択" + vbCrLf + "  ・全シートの倍率100%指定"

End Sub
```

- 全シートでA1選択、スクロール最上部移動、倍率100%を指定するマクロ
```
Sub MyTool_1()

Dim ws As Worksheet

For Each ws In Application.ActiveWorkbook.Worksheets

    ws.Activate

    ws.Range("A1").Select

    ActiveWindow.ScrollRow = 1

    ActiveWindow.ScrollColumn = 1

    ActiveWindow.Zoom = 100

Next ws

Application.ActiveWorkbook.Worksheets(1).Activate

MsgBox "以下の処理が完了しました。" + vbCrLf + "  ・全シートのセルA1選択" + vbCrLf + "  ・全シートのスクロール最上部移動" + vbCrLf + "  ・全シートの倍率100%指定"

End Sub
```