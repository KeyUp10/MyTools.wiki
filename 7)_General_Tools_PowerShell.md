## 実行ポリシー
![実行ポリシーについて1](https://github.com/user-attachments/assets/4b5322fe-63a3-4e41-b558-8e48b4d0a57a)

![実行ポリシーについて2](https://github.com/user-attachments/assets/8f58bd3f-9987-4ad8-8ff9-45efaf2f511a)

## x86有とx86無の違い
![PowerShellの32ビット版64ビット版の見分け方について](https://github.com/user-attachments/assets/3a6aa867-a5b5-4f16-b97c-7c0a73b40ed6)

## 比較演算子
![比較演算子](https://github.com/user-attachments/assets/e69d20bd-6eb7-4951-80d2-274008638479)

## PowerShell関数
![PowerShellを簡単に実行する方法](https://github.com/user-attachments/assets/9eadef79-3b85-4382-a8d5-46e6881e1692)

### プロファイルを作成する
New-item -type file -force $profile

### プロファイルを編集する(プロファイルをメモ帳で開く)
notepad $profile

## Tips
### DMARCポリシーが設定されているかどうかを確認する
`nslookup -type=txt _dmarc.example.com`

### DKIMが設定されているかどうかを確認する

`nslookup -type=txt セレクタ._domainkey.example.com`

### 現在の PATH の値を確認する
`$env:Path`

### 環境変数PATHの値をリスト形式で表示する
`$env:Path -split ";"`
