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

  - プロファイルが存在するか確認
```Test-Path $PROFILE```

  - プロファイルのパス確認
```$PROFILE```

  - プロファイルを作成する
```New-item -type file -force $profile```

  - 存在しない場合の作成
```
if (!(Test-Path $PROFILE)) {
    New-Item -ItemType File -Path $PROFILE -Force
}
```

  - プロファイルを編集する(プロファイルをメモ帳で開く)
```notepad $profile```

### PowerShell起動時に自動で読み込む関数を記載する領域について
![PowerShell起動時に自動で読み込む関数を記載する領域について2](https://github.com/user-attachments/assets/78c21169-f11d-4c38-b2c8-253132f804ac)

  - $PROFILE が指すファイルパスを Notepad で開く(Windows 11 の PowerShell 7)
```C:\Users\<ユーザー名>\Documents\PowerShell\Microsoft.PowerShell_profile.ps1```

  - Windows 11・PowerShell 7 で notepad $Profile を実行すると、「現在のユーザー・現在のホスト用 PowerShell 7 プロファイルファイル」をメモ帳で開く（存在しなければ空ファイルとして新規作成される）」 

  - このファイルに書いた内容（エイリアス、関数、環境変数など）は、PowerShell 7 を起動するたびに読み込まれる

PowerShell 7 と Windows PowerShell 5.1 の違いに注意
notepad $Profile は 実行している PowerShell の種類ごとに別ファイルを開く
| 実行環境 | 開かれるプロファイル |
| --- | --- |
| **PowerShell 7** | ``Documents\\PowerShell\\Microsoft.PowerShell_profile.ps1`` |
| **Windows PowerShell 5.1** | ``Documents\\WindowsPowerShell\\Microsoft.PowerShell_profile.ps1`` |

### PowerShellでウィンドウ背景を透明にする方法
<img width="827" height="564" alt="image" src="https://github.com/user-attachments/assets/acb8e024-61b0-4fdd-85fd-acb7f6e189b5" />

[PowerShellでウィンドウ背景を透明にする方法](https://www.choge-blog.com/%E3%83%A9%E3%82%A4%E3%83%95%E3%83%8F%E3%83%83%E3%82%AF/powershellwindowbackgroundtransparent/)

- Tips
  - ARPテーブルの内容を表示させる
```arp -a```

  - 通過するルーターのIPアドレスを1つずつ知る
```tracert 宛先```
IPの生存時間を1から順番に増やしながらUDPパケットを送信し、ICMP時間超過メッセージを無理矢理返させる。 通過するルーターのIPアドレスを1つずつ知ることができる。 障害の発生時などに特に威力を発揮するプログラム。 
https://ee.lbl.gov/

  - PowerShellのスクリプト実行ポリシーを変更する
```Set-ExecutionPolicy -Scope CurrentUser Bypass```

  - PowerShellのスクリプトの実行を禁止する
```Set-ExecutionPolicy -Scope CurrentUser Restricted```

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

  - ファイルのシンボリックリンクを作成する(※管理者権限が必要)
```New-Item -ItemType SymbolicLink -Path "C:\LinkFolder\report_01.pdf" -Value "D:\OriginalFolder\report_01.pdf"```

    | パラメータ | 指定する内容 | 説明 |
    |------------|--------------|------|
    | `-Path`    | リンクを作成する場所と名前 | 実際に作成されるシンボリックリンクの**パス**（つまりリンクファイルの名前と場所） |
    | `-Value`   | リンク先の実体のパス | シンボリックリンクが**参照する元のファイルやフォルダのパス** |

    - このコマンドを実行すると、`C:\LinkFolder` にアクセスすることで、実際には `D:\OriginalFolder` にアクセスしていることになります。
      - `C:\LinkFolder` が作成されるリンク
      - `D:\OriginalFolder` がリンク先の実体

    - 注意点
      - 管理者権限が必要です（PowerShellを「管理者として実行」）。
      - リンク先が存在していないとエラーになります。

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

  - TPMの設定を確認する(※管理者権限が必要)
```Get-Tpm```
    - TPM(Trusted Platform Module)とは
      - PC等に内蔵される(マザーボードに取り付けられている)セキュリティチップ
      - 耐タンパ性を持ち、鍵ペアの生成と格納、ハッシュ値の計算、乱数生成を行う
      - フルディスク暗号方式で、TPMに復号鍵を保管しておけば、ハードディスクが取り外され、持ち出されても、他のPCで読み取ることはできない
      - 逆に、マザーボードを交換した時は(TPMが変わるため)、ハードディスクが読み取れなくなる

  - 実行結果の例1
    - TpmPresent                : True
    - TpmReady                  : True
    - TpmEnabled                : True
    - TpmActivated              : True
    - TpmOwned                  : True

  - TPM（Trusted Platform Module）が物理的に搭載され、有効化され、初期化済みで、OSによって所有権が取得されている状態。
  - TPMが利用可能で、Windowsがセキュリティ機能に使える状態。

  - 各項目の意味
    - TpmPresent: マシンにTPMチップが物理的に存在するかどうか。`True`なら搭載済み
    - TpmReady: WindowsがTPMを使用できる状態かどうか。初期化や必要な設定が完了している場合に`True`
    - TpmEnabled: BIOS/UEFIでTPM機能が有効化されているか。無効化されていると`False`
    - TpmActivated: TPMがアクティブ化されているか。アクティブ化されていないとOSから利用できない
    - TpmOwned: OSまたは管理者がTPMの「所有権」を取得しているか。BitLockerなどの利用時に必要
    - ManufacturerId: TPMメーカーのID（数値形式） |
    - ManufacturerIdTxt: TPMメーカー名（例: `INTC`、`IFX`、`STM`など） |
    - ManufacturerVersion: TPMファームウェアのバージョン（簡易表示） |
    - ManufacturerVersionFull20: TPM 2.0の場合の完全なバージョン番号 |
    - SpecVersion**（環境によっては表示） | TPMの仕様バージョン（例: `2.0`） |

  - 実行結果の例2
    - PMが無効または未使用の場合の典型的な出力例
    - BIOS/UEFIでTPMが無効、または搭載されていない場合は、以下のように多くの項目が`False`となる

      - TpmPresent     : False   # 物理的にTPMがない場合
      - TpmReady       : False
      - TpmEnabled     : False
      - TpmActivated   : False
      - TpmOwned       : False

    - TPMが物理的に存在するが無効化されている場合 `TpmPresent`は`True`だが、`TpmEnabled`や`TpmActivated`が`False`になるケースがある
    - TPMが存在し有効だが未初期化の場合 `TpmPresent`と`TpmEnabled`は`True`だが、`TpmReady`や`TpmOwned`が`False`になることがある
    - TPMの有効/無効はBIOS/UEFI設定で切り替える - メーカーによって「PTT」「fTPM」など別名の場合もある
    - セキュリティ機能（BitLocker、Windows Hello、Credential Guardなど）を使う場合は、`TpmReady`と`TpmOwned`が`True`であることが望ましい

  -  さらに詳細な情報を取得する方法
      - TPMの仕様バージョンやサポート機能など、より詳細な情報を知りたい場合は WMI / CIM クラスを使用する
      - `SpecVersion`（TPM 1.2 / 2.0の区別）、`ManufacturerVersion`、`PhysicalPresenceVersionInfo` などの追加情報の取得が可能。
        - ```Get-WmiObject -Namespace "Root\CIMV2\Security\MicrosoftTpm" -Class Win32_Tpm```
        - ```Get-CimInstance -Namespace "Root\CIMV2\Security\MicrosoftTpm" -ClassName Win32_Tpm```新しいPowerShell

  - 補足
    - TPM 2.0かどうかは `SpecVersion` の値で確認可能（例: `"2.0, 1.16"` のように複数バージョンが列挙される場合あり）
    - `ManufacturerIdTxt` の代表例：  
      - `IFX` → Infineon  
      - `INTC` → Intel  
      - `STM` → STMicroelectronics  

    - `Get-Tpm` コマンドの出力から特定のプロパティだけを表示するには、`Select-Object` を使用する
      - ```Get-Tpm | Select-Object TpmPresent, TpmReady, TpmEnabled, TpmActivated, TpmOwned```

    - 出力をログに残したり、CSVに保存する場合
      - ```Get-Tpm | Select-Object TpmPresent, TpmReady, TpmEnabled, TpmActivated, TpmOwned | Export-Csv -Path "TPM_Status.csv" -NoTypeInformation```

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

  - Windowsのプロダクトキーを取得する
```(Get-WmiObject -query 'select * from SoftwareLicensingService').OA3xOriginalProductKey```

  - Microsoft Defender ウイルス対策の状態を確認する
```Get-MpComputerStatus```

    - AMRunningMode
      - 通常: Microsoft Defender ウイルス対策がアクティブ モードで実行されている
      - パッシブモード: Microsoft Defenderウイルス対策が実行されているが、デバイス上の主要なウイルス対策/マルウェア対策製品ではないことを意味します。Microsoft Defender for Endpoint にオンボードされており、特定の要件を満たすデバイスでのみ使用できます。
      - EDRブロックモード: Microsoft Defender ウイルス対策が実行されており、Microsoft Defender for Endpoint の機能であるブロック モードでのエンドポイントの検知と応答 (EDR) が有効になっていることを意味します。
      - SxS パッシブ モード: Microsoft Defenderウイルス対策が別のウイルス対策/マルウェア対策製品と共に実行されていることを意味し、限定的な定期的なスキャンが使用されます。

  - Windows Defender FW は 3 つのプロファイル { Public , Private , Domain } があり、プロファイル毎にアクセス制御ルールを以下のように設定できます。
    - Public: (誰がアクセスするか分からない環境という位置付けのため) 厳しめ
    - Private: (社内ネットワーク等利用者が限定される想定のため) 緩め
    - Domain: ActiveDirectory 環境に適した設定

  - Java が入っているかを PowerShell で確認する

    ```java -version```
    - Java が入っていれば、バージョン情報が表示される
      - 例: openjdk version "17.0.10"
    - 入っていなければ
      - java : 用語 'java' は… のようなエラーになる

    ```Get-Command java.exe -ErrorAction SilentlyContinue```
    - 見つかれば Java のパスが表示される
    - 見つからなければ何も表示されない

- パーセント(URL)エンコーディング
  - パーセント(URL)エンコーディングは、URIで使用できない文字を使う際に用いられるエンコード方式。URLエンコードとも呼ばれる
  - 対象となる文字はバイト単位で「%xx（xxは16進数）」という形式で表される


| ジャンル | 実現したいこと | コード |
|:----- |:----- |:----- |
| URL | エンコード(小文字)<br>PowerShell 5/7 どちらでも動く | ```[System.Web.HttpUtility]::UrlEncode("脆弱性診断")``` |
| | エンコード(大文字)<br>PowerShell 7 | ```[System.Net.WebUtility]::UrlEncode("脆弱性診断")``` |
| | デコード<br>PowerShell 5/7 どちらでも動く | ```[System.Web.HttpUtility]::UrlDecode("%e8%84%86%e5%bc%b1%e6%80%a7%e8%a8%ba%e6%96%ad")``` |
| | デコード<br>PowerShell 7 | ```[System.Net.WebUtility]::UrlDecode("%e8%84%86%e5%bc%b1%e6%80%a7%e8%a8%ba%e6%96%ad")``` |
| | | |

- ワンライナー

  - ```"脆弱性診断" | ForEach-Object { [System.Net.WebUtility]::UrlEncode($_) }```<br>```%E8%84%86%E5%BC%B1%E6%80%A7%E8%A8%BA%E6%96%AD```

  - ```"%E8%84%86%E5%BC%B1%E6%80%A7%E8%A8%BA%E6%96%AD" | ForEach-Object { [System.Net.WebUtility]::UrlDecode($_) }```<br>```脆弱性診断```

---
```
Start-Process 'C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe' `
    '--app="https://tenant.sharepoint.com/sites/xxx/SitePages/sample.aspx"'

Start-Sleep -Seconds 2

Add-Type -AssemblyName System.Windows.Forms

# フォーカス位置を初期化
[System.Windows.Forms.SendKeys]::SendWait('{F5}')
Start-Sleep -Seconds 1000

# Tab を18回送る（毎回同じ位置に当たる）
for ($i = 1; $i -le 18; $i++) {
    [System.Windows.Forms.SendKeys]::SendWait('{TAB}')
    Start-Sleep -Milliseconds 80
}
```
```
Start-Process 'C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe' `
    '--app="https://tenant.sharepoint.com/sites/xxx/SitePages/sample.aspx" --window-size=800,600 --window-position=112,84 --force-device-scale-factor=1'

Start-Sleep -Seconds 2

Add-Type -AssemblyName System.Windows.Forms

# ① ズーム初期化
[System.Windows.Forms.SendKeys]::SendWait('^0')
Start-Sleep -Milliseconds 300

# ② フォーカス初期化（F5）
[System.Windows.Forms.SendKeys]::SendWait('{F5}')
Start-Sleep -Seconds 1

# ③ Tab で本文の位置へ移動
for ($i = 1; $i -le 18; $i++) {
    [System.Windows.Forms.SendKeys]::SendWait('{TAB}')
    Start-Sleep -Milliseconds 80
}

# ④ 必要ならズーム調整
[System.Windows.Forms.SendKeys]::SendWait('^-')
[System.Windows.Forms.SendKeys]::SendWait('^-')
[System.Windows.Forms.SendKeys]::SendWait('^-')
[System.Windows.Forms.SendKeys]::SendWait('^-')
```
---