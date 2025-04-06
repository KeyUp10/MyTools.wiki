## PowerShell関数 
### ランダムな文字列を生成する
`Add-type -AssemblyName System.Web`

`function Generate-Randomized-Password([int]$a, [int]$b) {`

`     [System.Web.Security.Membership]::GeneratePassword($a, $b)`

`}`

### テキストファイルを生成する
`function PP{`

`#カレントフォルダに新規ファイル(PP.txt)を作成する`

`New-Item -Path "PP.txt" -ItemType File -Force`

`#作成した新規ファイルに規定の文字列を挿入する`

`Write-Output ``

`"-------------------------" ``

`"DPS_Number: ;" ``

`"DPS_Type: ;" ``

`"Date: ;" ``

`"" ``

`"-------------------------" ``

`"DPS_Number: ;" ``

`"DPS_Type: ;" ``

`"Date: ;" ``

`"" ``

`"-------------------------" ``

`"DPS_Number: ;" ``

`"DPS_Type: ;" ``

`"Date: ;" ``

`"" ``

`"-------------------------" ``

`| Out-File "PP.txt"`

`}`




