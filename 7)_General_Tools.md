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

### テキストファイルを項目とともに生成する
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
