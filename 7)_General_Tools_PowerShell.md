## 実行ポリシー
![実行ポリシーについて1](https://github.com/user-attachments/assets/4b5322fe-63a3-4e41-b558-8e48b4d0a57a)

![実行ポリシーについて2](https://github.com/user-attachments/assets/8f58bd3f-9987-4ad8-8ff9-45efaf2f511a)

## x86有とx86無の違い
![PowerShellの32ビット版64ビット版の見分け方について](https://github.com/user-attachments/assets/3a6aa867-a5b5-4f16-b97c-7c0a73b40ed6)

## 比較演算子
![比較演算子](https://github.com/user-attachments/assets/e69d20bd-6eb7-4951-80d2-274008638479)

## Tips
### DMARCポリシーが設定されているかどうかを確認する
`nslookup -type=txt _dmarc.example.com`

### DKIMが設定されているかどうかを確認する

`nslookup -type=txt セレクタ._domainkey.example.com`

### 現在の PATH の値を確認する
`$env:Path`

### PATHをリスト形式で見やすくする
`$env:Path -split ";"`

## PowerShell関数
![PowerShellを簡単に実行する方法](https://github.com/user-attachments/assets/9eadef79-3b85-4382-a8d5-46e6881e1692)

### プロファイルを作成する
New-item -type file -force $profile

### プロファイルを編集する(プロファイルをメモ帳で開く)
notepad $profile

### ランダムな文字列を生成する
`Add-type -AssemblyName System.Web`

`function Generate-Randomized-Password([int]$a, [int]$b) {`

`     [System.Web.Security.Membership]::GeneratePassword($a, $b)`

`}`

### PP(テキストファイルを項目とともに生成する)
`function PP{`

`#カレントフォルダに新規ファイル(PP.txt)を作成する`

`New-Item -Path "PP.txt" -ItemType File -Force`

`#作成した新規ファイルに規定の文字列を挿入する`

Write-Output `

"-------------------------" `

"Data_1: ;" `

"Data_2: ;" `

"Data_3: ;" `

"" `

"-------------------------" `

"Data_1: ;" `

"Data_2: ;" `

"Data_3: ;" `

"" `

"-------------------------" `

"Data_1: ;" `

"Data_2: ;" `

"Data_3: ;" `

"" `

"-------------------------" `

| Out-File "PP.txt"

}

### PP1(PP.txtのデータを縦1行に並べる)
function PP1{

     $str = Get-Content PP.txt
     $str = $str.Replace(' ', '')
     $array = $str.split(";")
     $array | Out-File PP1.txt

}

### PP2(PP1.txtのデータを項目ごとに並べ変える)
function PP2{

     #-----------------------------------------------------------------------------------
     #「PP2.txt」を新規作成する
     New-Item PP2.txt -ItemType file -Force
     #-----------------------------------------------------------------------------------

     #-----------------------------------------------------------------------------------
     #「PP1.txt」の内容を変数dataにセット
     $data=Get-Content PP1.txt
     #-----------------------------------------------------------------------------------

     #-----------------------------------------------------------------------------------
     #「PP1.txt」の"Data_1:"を含む行の行数を変数lines_Zにセット
     $lines_Z=Select-String "Data_1:" PP1.txt | ForEach-Object {$($_ -split":")[1]}

     foreach ($item in $lines_Z) {

     #「PP2.txt」に追記モードで記述する
     $data[$item-1] | Out-File -FilePath PP2.txt -Append

     }
     #-----------------------------------------------------------------------------------

     #-----------------------------------------------------------------------------------
     #「PP1.txt」の"Data_2:"を含む行の行数を変数lines_Zにセット
     $lines_Z=Select-String "Data_2:" PP1.txt | ForEach-Object {$($_ -split":")[1]}

     foreach ($item in $lines_Z) {

     #「PP2.txt」に追記モードで記述する
     $data[$item-1] | Out-File -FilePath PP2.txt -Append

     }
     #-----------------------------------------------------------------------------------

     #-----------------------------------------------------------------------------------
     #「PP1.txt」の"Data_3:"を含む行の行数を変数lines_Zにセット
     $lines_Z=Select-String "Data_3:" PP1.txt | ForEach-Object {$($_ -split":")[1]}

     foreach ($item in $lines_Z) {

     #「PP2.txt」に追記モードで記述する
     $data[$item-1] | Out-File -FilePath PP2.txt -Append

     }
     #-----------------------------------------------------------------------------------

     #-----------------------------------------------------------------------------------
     #「PP1.txt」の"Data_4:"を含む行の行数を変数lines_Zにセット
     $lines_Z=Select-String "Data_4:" PP1.txt | ForEach-Object {$($_ -split":")[1]}

     foreach ($item in $lines_Z) {

     #「PP2.txt」に追記モードで記述する
     $data[$item-1] | Out-File -FilePath PP2.txt -Append

     }
     #-----------------------------------------------------------------------------------

}

### Stream1(ディレクトリ内のファイル名をStream1.txtに書き出す)
function Stream1{

     Get-ChildItem -Recurse | Out-File Stream1.txt

}

### Stream2(ディレクトリ内のファイル名をStream2.txtに書き出す)
function Stream2{

     Get-ChildItem -Name -Recurse | Out-File Stream2.txt

}
