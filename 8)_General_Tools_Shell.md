## Shell
### base64でエンコードする
`echo [hogehoge] | base64`

### base64をデコードする
`echo [aG9nZWhvZ2UK] | base64 -d`

### DMARCポリシーが設定されているかどうかを確認する
`dig _dmarc.example.com txt`

### DKIMが設定されているかどうかを確認する
`dig セレクタ._domainkey.example.com txt`