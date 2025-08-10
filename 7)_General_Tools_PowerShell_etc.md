## PowerShellを扱う上でのコツ
[where-objectとselect-object](https://milestone-of-se.nesuke.com/sv-basic/windows-basic/powershell-object/)

## 実行ポリシー
![実行ポリシーについて1](https://github.com/user-attachments/assets/4b5322fe-63a3-4e41-b558-8e48b4d0a57a)

![実行ポリシーについて2](https://github.com/user-attachments/assets/8f58bd3f-9987-4ad8-8ff9-45efaf2f511a)

### PowerShellが実行できる状態
![PowerShellが実行できる状態2](https://github.com/user-attachments/assets/d278f446-775c-4f1c-989b-65934ca3c81c)

### PowerShellが実行できない状態
![PowerShellが実行できない状態2](https://github.com/user-attachments/assets/fa8ad96e-8380-41fc-ae76-8b04d051e7eb)

### 【Set-ExecutionPolicy】PowerShellで実行ポリシーを変更する方法
[【Set-ExecutionPolicy】PowerShellで実行ポリシーを変更する方法](https://cheshire-wara.com/powershell/ps-cmdlets/sequrity/set-executionpolicy/)

### x86有とx86無の違い
![PowerShellの32ビット版64ビット版の見分け方について](https://github.com/user-attachments/assets/3a6aa867-a5b5-4f16-b97c-7c0a73b40ed6)

## 比較演算子
![比較演算子](https://github.com/user-attachments/assets/e69d20bd-6eb7-4951-80d2-274008638479)

## PowerShell関数
### プロファイルについて
![PowerShellを簡単に実行する方法](https://github.com/user-attachments/assets/9eadef79-3b85-4382-a8d5-46e6881e1692)

### PowerShell起動時に自動で読み込む関数を記載する領域について
![PowerShell起動時に自動で読み込む関数を記載する領域について2](https://github.com/user-attachments/assets/78c21169-f11d-4c38-b2c8-253132f804ac)

- Tips
  - PowerShellのスクリプト実行ポリシーを変更する
```Set-ExecutionPolicy -Scope CurrentUser Bypass```

  - PowerShellのスクリプトの実行を禁止する
```Set-ExecutionPolicy -Scope CurrentUser Restricted```

  - プロファイルを作成する
```New-item -type file -force $profile```

  - プロファイルを編集する(プロファイルをメモ帳で開く)
```notepad $profile```

  - DMARCポリシーが設定されているかどうかを確認する
```nslookup -type=txt _dmarc.example.com```

  - DKIMが設定されているかどうかを確認する
```nslookup -type=txt セレクタ._domainkey.example.com```

  - 現在の PATH の値を確認する
```$env:Path```

  - 環境変数PATHの値をリスト形式で表示する
```$env:Path -split ";"```

  - 曜日を取得する
```(get-date).DayOfWeek```

  - 日時を取得する
```Get-Date```

  - ファイルのシンボリックリンクを作成する
```New-Item -ItemType SymbolicLink -Path 【】 -Value 【】```

  - ファイルのシンボリックリンクを削除する
```del 【】```

  - フォルダのシンボリックリンクを作成する
```New-Item -Type SymbolicLink -Path 【】 -Value 【】```

  - フォルダのシンボリックリンクを削除する
```(Get-Item 【】).Delete()```

  - Hash値(SHA256)を取得する
```Get-FileHash 'HogeHoge.EXE'```
```(Get-FileHash 'HogeHoge.EXE').Hash.ToLower()```

  - アルゴリズムを指定してHash値を取得する
```Get-FileHash 'HogeHoge.EXE' -Algorithm 【】```

  - 対応しているハッシュアルゴリズム
    - SHA1
    - SHA256（デフォルト）
    - SHA384
    - SHA512
    - MD5（セキュリティ的には推奨されません）

  - コンピュータまたはGPOの6to4設定を取得する
```Get-Net6to4Configuration```

  - コンピュータに搭載されている全ての可視ネットワークアダプタの情報を取得する
```Get-NetAdapter```

  - TPMの設定を確認する
```Get-Tpm```

  - 仮想スイッチの詳細情報を取得する
```Get-VMSwitch -Name "(仮想スイッチ名)" | fl```

  - 仮想スイッチに関連するNICチーミングの情報を取得する
```Get-VMSwitchTeam -Name "(仮想スイッチ名)" | fl```

  - UUIDを取得する
    - 1. **WMICを使用する方法（古い方法）**
   ```powershell
   wmic path win32_computersystemproduct get UUID
   ```
      - `wmic`は古いツールであり、最新のWindowsでは非推奨となっています。

    - 2. **PowerShellを使用する方法（推奨）**
   ```powershell
   (Get-WmiObject -Class Win32_ComputerSystemProduct).UUID
   ```
      - `Get-WmiObject`を使うことで、UUIDを取得できます。
      - `wmic`よりもPowerShellのネイティブな方法として推奨されます。

    - 3. **PowerShellの新しい方法（CIMを使用）**
   ```powershell
   (Get-CimInstance -ClassName Win32_ComputerSystemProduct).UUID
   ```
      - `Get-CimInstance`は`Get-WmiObject`の後継であり、より新しいPowerShell環境で推奨されます。

  - 新しいGUIDを生成する
```[Guid]::NewGuid()```
このコードを実行すると、新しいGUID（グローバル一意識別子）が生成されます。

  - 既存のGUIDを文字列として利用する
```$guid = [Guid]::NewGuid()```
```$guid.ToString()```
GUIDを文字列として取得したい場合は、このコードを実行します。

  - マシン固有のGUIDを確認する（WindowsのインストールID）
```Get-WmiObject -Class Win32_OperatingSystem | Select-Object -ExpandProperty SerialNumber```
このコマンドを実行すると、WindowsのインストールID（シリアル番号）が表示されます。これは一意の識別子の一種です。

  - ネットワークアダプタのGUIDを取得する
```Get-NetAdapter | Select-Object Name, InterfaceGuid```
このコマンドを実行すると、ネットワークアダプタに関連付けられたGUIDが確認できます。

  - Windowsシステムに関する情報からUUID（GUIDの一種）を取得
```Get-WmiObject -Class Win32_ComputerSystemProduct | Select-Object -ExpandProperty UUID```
このコマンドを実行すると、システムのUUID（Universally Unique Identifier）が取得できます。

  - Windowsのライセンスを取得する
```(Get-WmiObject -query 'select * from SoftwareLicensingService').OA3xOriginalProductKey```

  - Microsoft Defender ウイルス対策の状態を確認する
```Get-MpComputerStatus```

[AMRunningMode]

通常: 
Microsoft Defender ウイルス対策がアクティブ モードで実行されている

パッシブモード: 
Microsoft Defenderウイルス対策が実行されているが、デバイス上の主要なウイルス対策/マルウェア対策製品ではないことを意味します。
Microsoft Defender for Endpoint にオンボードされており、特定の要件を満たすデバイスでのみ使用できます。

EDRブロックモード:
Microsoft Defender ウイルス対策が実行されており、
Microsoft Defender for Endpoint の機能であるブロック モードでのエンドポイントの検知と応答 (EDR) が有効になっていることを意味します。

SxS パッシブ モード:
Microsoft Defenderウイルス対策が別のウイルス対策/マルウェア対策製品と共に実行されていることを意味し、限定的な定期的なスキャンが使用されます。

  - Windows Defender FW は 3 つのプロファイル { Public , Private , Domain } があり、プロファイル毎にアクセス制御ルールを以下のように設定できます。
    - Public: (誰がアクセスするか分からない環境という位置付けのため) 厳しめ
    - Private: (社内ネットワーク等利用者が限定される想定のため) 緩め
    - Domain: ActiveDirectory 環境に適した設定

  - Windowsのnetコマンドについて
Windowsのnetコマンドは、ネットワークなどの状態を調査したり、設定を変更したりすることのできるコマンドです。
Linuxサーバのファイルサービスやプリントサービスにアクセスできない場合など、Windowsネットワークのトラブルシューティングを行う場合、
netコマンドを使うことで問題の切り分けを行うことができます。
ファイルやプリンタ、共有サービスに関連する主なサブコマンドは以下の通りです。

```net share```
    - ローカルリソースの公開や、公開した共有リソースの確認、変更、公開削除を行うためのコマンド。

```net use```
    - 共有リソースとして公開されているネットワークドライブの確認や、共有リソースをローカルで使用するためのドライブへのマッピングの作成、削除を行うためのコマンド。

```net view```
    - 特定のコンピューターが公開している共有リソースの一覧を調べるためのコマンド。

```net file```
    - 公開したローカルリソースのうち、外部のコンピューターで使用されているファイルの一覧の表示、強制終了を行うためのコマンド。

```net session```
    - ローカルの共有リソースにアクセスしているクライアントの一覧表示や強制終了を行うためのコマンド。

```net print```
    - 共有プリンタの情報や印刷キューの情報の表示や設定を行うためのコマンド。