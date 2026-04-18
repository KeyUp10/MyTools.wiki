- Excel
  - [Excelで「配色」に迷わない、デフォルトテーマという最適解](https://xtech.nikkei.com/atcl/nxt/column/18/00286/061700367/)

- Excel VBA 構想1
  - 特定のフォルダにある、特定のExcelファイルの、特定のシートを自身のSheet2にコピーする
  - XX列を「YYYY/MM/DD」以降でソートし、Sheet3にコピーする
  - Sheet4以降、項番の番号ごとにSheetを作成する。Sheet名は項番の番号とする。
  - Sheet3の行データを3)で作ったsheetの最終行に追加する。
  - Sheet4以降の各シートで重複を排除する

- [脱VBA初心者！VLOOKUP関数の基礎の基礎をわかりやすく解説！](https://www.sejuku.net/blog/29654)

- [【VBA】VLookupで別シートを参照する【Worksheetsを使います】](https://daitaideit.com/vba-vlookup-sheet/)

- [【エクセルVBA】VBEの背景色や文字色を変更して画面を見やすくしよう](https://tonari-it.com/excel-vba-vbe-syntax-highlight/)

```
=IF(COUNTIF($A$2:A2,A2)=1,"","〇")
```
- [Excelの重複データ、該当箇所に「○」をつけるやり方は？　関数トレーニングに最適](https://xtech.nikkei.com/atcl/nxt/column/18/00286/082500377/)
  - COUNTIF関数は引数「範囲」から引数「検索条件」に指定した値の個数を返す。
  - 範囲の始点は「＄A＄2」の絶対参照、終点は「A2」の相対参照になっている点がポイント。オートフィルにより、相対参照部分が変化する。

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

- 全シートの右側ヘッダーにユーザ入力の値を挿入するマクロ(※その他のヘッダー情報、フッター情報はクリアする)
```
Sub MyTool_2()

Dim ws As Worksheet
Dim DocuNum As Variant
Dim MyResult As String

DocuNum = InputBox("文書番号を入力してください", "文書番号の入力", "6桁の数字を指定してください")

If DocuNum Like "######" = False Then

    MsgBox "6桁の数字が入力されなかったため、処理をせずに終了します。"
    
    Exit Sub

End If

MyResult = TypeName(DocuNum)

If MyResult = "String" Then

    DocuNum = CLng(DocuNum)

Else

    MsgBox "想定外の値が入力されたため、処理をせずに終了します。"

    Exit Sub

End If

For Each ws In Application.ActiveWorkbook.Worksheets

    ws.Activate

    With ActiveSheet.PageSetup
    
    .LeftHeader = "" '左側ヘッダー: なし
    .CenterHeader = ""  '中央ヘッダー: なし
    .RightHeader = "&""游ゴシック""&11文書番号: " & DocuNum
    .LeftFooter = "" '左側フッター: なし
    .CenterFooter = "" '中央フッター: なし
    .RightFooter = "" '右側 フッター: なし

    End With

Next ws

Application.ActiveWorkbook.Worksheets(1).Activate

MsgBox "以下の処理が完了しました。" + vbCrLf + "  ・右側ヘッダーへの文書番号入力"

End Sub
```



- 全シートのヘッダー情報をクリアするマクロ
```
Sub MyTool_2_All_Header_Clear()

Dim ws As Worksheet

For Each ws In Application.ActiveWorkbook.Worksheets

    ws.Activate

    With ActiveSheet.PageSetup
    
    .LeftHeader = "" '左側ヘッダー: なし
    .CenterHeader = ""  '中央ヘッダー: なし
    .RightHeader = "" '右側ヘッダー: なし

    End With

Next ws

Application.ActiveWorkbook.Worksheets(1).Activate

MsgBox "以下の処理が完了しました。" + vbCrLf + "  ・左側、中央、右側ヘッダーの削除"

End Sub
```

- 全シートのフッター情報をクリアするマクロ
```
Sub MyTool_3_All_Footer_Clear()

Dim ws As Worksheet

For Each ws In Application.ActiveWorkbook.Worksheets

    ws.Activate

    With ActiveSheet.PageSetup

    .LeftFooter = "" '左側フッター: なし
    .CenterFooter = "" '中央フッター: なし
    .RightFooter = "" '右側 フッター: なし

    End With

Next ws

Application.ActiveWorkbook.Worksheets(1).Activate

MsgBox "以下の処理が完了しました。" + vbCrLf + "  ・左側、中央、右側フッターの削除"

End Sub
```

- 全シートの右側ヘッダーにユーザ入力の値を挿入するマクロ
```
Sub MyTool_4_RightHeader_DocuNum()

Dim ws As Worksheet
Dim DocuNum As Variant
Dim MyResult As String

DocuNum = InputBox("文書番号を入力してください", "文書番号の入力", "6桁の数字を指定してください")

If DocuNum Like "######" = False Then

    MsgBox "6桁の数字が入力されなかったため、処理をせずに終了します。"
    
    Exit Sub

End If

MyResult = TypeName(DocuNum)

If MyResult = "String" Then

    DocuNum = CLng(DocuNum)

Else

    MsgBox "想定外の値が入力されたため、処理をせずに終了します。"

    Exit Sub

End If

For Each ws In Application.ActiveWorkbook.Worksheets

    ws.Activate

    With ActiveSheet.PageSetup
    
    .RightHeader = "&""游ゴシック""&11文書番号: " &amp; DocuNum

    End With

Next ws

Application.ActiveWorkbook.Worksheets(1).Activate

MsgBox "以下の処理が完了しました。" + vbCrLf + "  ・右側ヘッダーへの文書番号入力"

End Sub

