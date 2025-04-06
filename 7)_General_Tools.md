## PowerShell関数 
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

### PP1(PP.txtのデータを配列に入れ、縦1行に並べる)
function PP1{

     $str = Get-Content PP.txt
     $str = $str.Replace(' ', '')
     $array = $str.split(";")
     $array | Out-File PP1.txt

}






### PP2()
