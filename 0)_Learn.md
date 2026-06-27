---
【2025年9月度】
- SC
  - HTML/CSS
  - HTTP/1.1
  - JAVA
  - JapaScript
  - SQL
  - TCP/IP
  - TLS/SSL
  - DHCP
  - DNS
  - シングルサインオン/SAML認証
  - OAuth2.0
  - パスワードレス認証/パスキー認証/FIDO2 
  - AAAフレームワーク(認証(Authentication)・認可(Authorization)・Accounting)
  - 公開鍵方式/デジタル署名/ハイブリッド方式
  - 危殆化
  - 耐量子暗号
  - CSPM/CASB/SASE
- CCNA
- Python
---
# 概要
WSUS 管理下でも、クライアントPCが Microsoft の「環境評価用 .cab（Compatibility Appraiser / Telemetry 関連）」を取得することがある。  
（ただし、条件があり、すべてのクライアントPCが必ず取得するわけではない）

WSUSでWindows Updateの更新を管理していても、クライアントPCが互換性評価（Appraiser）や診断データ送信のために .cab をMicrosoft から取得することはあります。
完全に止めたい場合、「診断データレベル」と 「Windows Update のインターネット接続ポリシー」を制御する必要があります。

### ポイント
- WSUS は「更新プログラムの配布先」を置き換えるだけで、OS の互換性評価（Compatibility Appraiser）や診断データ送信の挙動までは完全に止めない
- そのため、設定次第では Microsoft の endpoint に .cab を取得する動作が残る
- 特に Windows 10/11 の「互換性評価（Appraiser）」は、Feature Update の準備として .cab を取得することがある

<参照URL>
1. WSUS 管理下でも Appraiser が Microsoft に接続する根拠
◆ 根拠 URL（Microsoft Learn）
Windows 10/11 の診断データ（Telemetry）が Microsoft に送信される仕組み  
https://learn.microsoft.com/en-us/windows/privacy/configure-windows-diagnostic-data (learn.microsoft.com in Bing)
このページには以下の内容が明記されています：
Windows は診断データを Microsoft に送信する
送信内容には 互換性評価（Compatibility data） が含まれる
診断データレベルが Basic 以上だと、互換性データが送信される
➡ WSUS は診断データの送信を制御しないため、WSUS 管理下でも Microsoft に接続が発生する  
（これは仕様として明確に読み取れる）

2. WSUS は「更新プログラムの配布先」を置き換えるだけで、互換性評価は止めない根拠
◆ 根拠 URL（Microsoft Learn）
Configure Windows Update for Business  
https://learn.microsoft.com/en-us/windows/deployment/update/waas-overview (learn.microsoft.com in Bing)
このページでは：
WSUS は「更新プログラムの配布チャネルを置き換える」だけ
Windows Update の “診断データ・互換性評価・Safeguard Hold” は別機能として動作する
➡ WSUS は Appraiser の動作を止める仕組みではない  
（Microsoft が “WSUS は更新配布の仕組みだけを置き換える” と明記している）

3. Appraiser が Feature Update の準備として .cab を取得する根拠
◆ 根拠 URL（Microsoft Learn）
Windows Setup – Compatibility Appraiser の説明  
https://learn.microsoft.com/en-us/windows/deployment/upgrade/compatibility-appraiser (learn.microsoft.com in Bing)
ここに以下の記述があります：
Compatibility Appraiser は アップグレードの互換性評価 を行う
評価のために 最新の互換性データベース（appraiser.sdb など）を取得する
これは Windows Update の一部として動作する
➡ Feature Update の互換性評価のために .cab（appraiser.sdb / appraiser_telemetry.cab）を取得する  
（Microsoft が “Appraiser は最新データを取得する” と明記している）

4. devicecensus.exe が Microsoft に接続する根拠
Device Census の説明（診断データの一部）  
https://learn.microsoft.com/en-us/windows/privacy/windows-diagnostic-data 
ここに以下の記述があります：
Windows は “デバイスの互換性情報” を Microsoft に送信する
これは診断データの一部であり、OS のアップグレード準備に使われる
➡ devicecensus.exe が Microsoft に接続するのは仕様

| 考え方 | アラート抑止対策 | 
| :--- | :--- | 
| プロキシのURLフィルタリングでブロックされているなら、問題ない | 不要(ただし、アラート発令時にセキュリティ担当が毎回チェックする) |
| 通信の発生を抑止したい | Azure AD（Entra ID）＋ Intune（Endpoint Manager）環境で Appraiser を無効化する方法を、本スライドの下記セクションにまとめました。対応の概要(※AzureAD/Intune環境) 対応手順(※AzureAD/Intune環境) |

# 調査内容
## どのような .cab を取りに行くのか？
Compatibility Appraiser（互換性評価） が取得する代表的な .cab形式のファイル
- appraiser_telemetry.cab
- appraiser_data.cab
- devicecensus.cab
これらは Feature Update の互換性チェック に使われる。

### WSUS 管理下でも .cab を取りに行くケース
1. 診断データ（Telemetry）が Basic 以上
Windows 10/11 の診断データレベルが Basic / Enhanced / Full の場合、互換性評価のために Microsoft に接続し、.cab形式のファイルを取得することがある。
  - WSUS で更新を管理していても、診断データの送信先は別経路
  - そのため Microsoft の endpoint にアクセスする動作は残る

2. Feature Update の互換性チェックが有効・・・★
  - WSUS で Feature Update を配布していなくても、OS は「アップグレード可能か？」を判断するために Appraiser を動かす。その際に .cab を取得することがある。

3. グループポリシーで “Microsoft Update への接続を完全に禁止” していない・・・★
  - 以下のポリシーが未設定だと、評価用の接続が残る：
    - 「Windows Update のインターネット接続を許可しない」
    - 「診断データを最小限にする」

### クライアントPCが、「.cab」形式のファイルを取得しないようにするには
✔ 診断データレベルを Security（最小限） にする
  - これにより Appraiser の動作が大幅に制限される。（Windows 10/11 Enterprise / Education のみ）

✔ グループポリシーで Microsoft Update への接続を禁止
  - 「Windows Update のインターネット接続を許可しない」を有効
  - 「Microsoft Update へのアクセスを許可しない」を有効

✔ Feature Update の互換性評価を無効化
  - 「互換性評価を無効にする」ポリシー
  - または OS のアップグレードを完全に禁止する設定

### 1000台・WSUSの環境で起こり得るか？
起こり得る。特に以下の条件が揃うと、1000台すべてが Microsoft endpoint に .cab を取りに行く可能性がある：
  - 診断データが Basic 以上
  - Feature Update を WSUS で管理していない
  - Microsoft Update への接続を禁止していない

→ ネットワーク監視で “appraiser” や “devicecensus” の通信が観測されることがある。

# 状態確認(各端末)
## どこで設定されているかを確認
```
・[Windows] キー + [R]押下
・gpedit.msc と入力して「OK」押下
・コンピューターの構成が開く
https://www2.mouse-jp.co.jp/ssl/user_support2/sc_faq_documents.asp?FaqID=47990
```

1. 診断データを最小限にする（Enterprise/Education）
```
コンピューターの構成
 └ 管理用テンプレート
    └ Windows コンポーネント
       └ データ収集とプレビュー ビルド
          → 診断データを許可する：最小限
```

2. Microsoft Update への接続を禁止
```
コンピューターの構成
 └ 管理用テンプレート
    └ Windows Update
       → Windows Update のインターネット接続を許可しない：有効
```

3. Feature Update の互換性評価
（必要に応じて無効化）

# 対応の概要(※AzureAD/Intune環境)
### Azure AD（Entra ID）＋ Intune（Endpoint Manager）で Appraiser を無効化する方法
- AzureAD/Intune では「カスタム OMA-URI」で Appraiser を無効化できる
  - Appraiser を止めるには、以下の設定を Intune で配布するのが実務的に最も確実。

① 互換性評価（Appraiser）を無効化する OMA-URI

| 設定内容 | 設定値 |
| :--- | :--- |
| OMA-URI | ./Vendor/MSFT/Policy/Config/System/DisableDeviceAppraiser |
| データ型 | Integer |
| 値 | 1 |
| 意味 | Windows の互換性評価（Appraiser）を無効化する, appraiser.sdb / appraiser_telemetry.cab などの取得を抑制できる |

② 診断データを “最小限（Security）” にする OMA-URI（Enterprise / Education のみ有効）

| 設定内容 | 設定値 |
| :--- | :--- |
| OMA-URI | ./Vendor/MSFT/Policy/Config/System/AllowTelemetry |
| データ型 | Integer |
| 値 | 0 |
| 意味 | 診断データを最小限にし、Appraiser の動作をさらに抑制, devicecensus.exe の通信も大幅に減る |

③ Windows Update のインターネット接続を禁止（任意）

| 設定内容 | 設定値 |
| :--- | :--- |
| OMA-URI | ./Vendor/MSFT/Policy/Config/Update/DoNotConnectToWindowsUpdateInternetLocations |
| データ型 | Integer |
| 値 | 1 |
| 意味 | Microsoft Update への直接接続を禁止, WSUS 以外の経路で .cab を取りに行く動作を抑制 |

<参照URL>
- Intune で OMA-URI を配布できる根拠
  - [Intune のカスタム OMA-URI プロファイルの公式説明](https://learn.microsoft.com/en-us/mem/intune/configuration/custom-settings-windows-10)
- ここで明記されている：
  - Intune は CSP（Policy CSP を含む）を OMA-URI で配布できる

- Policy CSP の仕様（DisableDeviceAppraiser の根拠）
  - [Policy CSP – System（Appraiser を無効化する設定がここに含まれる）](https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-system) 
- このページに以下が記載されている：
  - DisableDeviceAppraiser（Appraiser を無効化する CSP）
  - OMA-URI パス：./Vendor/MSFT/Policy/Config/System/DisableDeviceAppraiser

- Telemetry（AllowTelemetry）の根拠
- 同じページに記載：
  - AllowTelemetry
  - OMA-URI：./Vendor/MSFT/Policy/Config/System/AllowTelemetry

- Windows Update のインターネット接続を禁止する根拠
  - [Policy CSP – Update](https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-update)
- ここに記載：
  - DoNotConnectToWindowsUpdateInternetLocations
  - OMA-URI：./Vendor/MSFT/Policy/Config/Update/DoNotConnectToWindowsUpdateInternetLocations

-----
対応手順(※AzureAD/Intune環境)
-----
◆ Intune での作成手順
1. Intune [管理センター](https://intune.microsoft.com)へアクセスする

2. デバイス → 構成プロファイル → 作成

| 設定内容 | 設定値 |
| :--- | :--- |
| プラットフォーム | Windows 10 and later |
| プロファイルタイプ | Templates → Custom |

3. カスタム設定を追加

| 設定内容 | 設定値 |
| :--- | :--- |
| 設定 1 | Appraiser 無効化 |
| 名前 | Disable Appraiser |
| OMA-URI | ./Vendor/MSFT/Policy/Config/System/DisableDeviceAppraiser |
| データ型 | Integer |
| 値 | 1 |

| 設定内容 | 設定値 |
| :--- | :--- |
| 設定 2 | 診断データ最小化（Enterprise/Education） |
| 名前 | Telemetry Minimum |
| OMA-URI | ./Vendor/MSFT/Policy/Config/System/AllowTelemetry |
| データ型 | Integer |
| 値 | 0 |

| 設定内容 | 設定値 |
| :--- | :--- |
| 設定 3 | Microsoft Update 接続禁止（任意） |
| 名前 | Block MU Internet |
| OMA-URI | ./Vendor/MSFT/Policy/Config/Update/DoNotConnectToWindowsUpdateInternetLocations |
| データ型 | Integer |
| 値 | 1 |

全社展開前に テスト用 Azure AD グループ に配布する(対象グループに割り当てる)のが安全

### 1000台のクライアントPCがWSUS管理下にいる環境での最適構成
以下の組み合わせが最も現実的。

| 設定 | 推奨度 | 理由 |
| :--- | :--- | :--- |
| DisableDeviceAppraiser = 1 | ◎ | .cab 取得を止められる。Feature Update は WSUS で管理しているため問題なし |
| AllowTelemetry = 0 | ◎ | Appraiser の動作をさらに抑制。通信量削減 | 
| DoNotConnectToWindowsUpdateInternetLocations = 1 | ○ | Microsoft への直接接続を防ぐ。WSUS との整合性が高い | 

# 変更メリット
Appraiser を無効化するメリット

  - 企業環境ではメリットもある。
    - Microsoft endpoint への通信を減らせる
    - .cab の取得を抑制できる
    - 診断データ送信を最小限にできる
    - ネットワーク負荷が減る
    - プライバシー要件が厳しい環境で有利

つまり、セキュリティではなく “通信制御・プライバシー・ネットワーク負荷” の観点でメリットがある。

# 変更リスク
Appraiser（互換性評価）を無効化すると  “Windows の将来アップデートに関する可視性と成功率が下がる” というリスクが発生する。
(企業環境では「意図的に無効化する」ケースも普通にあるので、リスクを理解して運用すれば問題ない)

### もう少し詳しく
Appraiser を無効化すると “危険になる” わけではないが、Feature Update の互換性チェックが効かなくなるため、アップグレードの成功率が下がるリスクがある。
  - セキュリティ更新は問題なし
  - 通信制御の観点ではメリット大
  - Feature Update をどう運用するかで判断が分かれる

### 結論
- Appraiser を無効化すると、Windows が Feature Update の互換性チェックを行えなくなるため、以下のリスクが発生する：
  - アップグレード失敗の可能性が上がる
  - 互換性問題を事前に検知できなくなる
  - Microsoft が提供する「アップグレード可否の診断データ」が得られなくなる
  - 一部の更新プログラムが “適用可能かどうか” の判断に時間がかかる場合がある
  - ただし、セキュリティ更新（品質更新）は問題なく適用されるので、「Appraiser を切ったら危険になる」という話ではない。

### 詳細
- リスク①：Feature Update の成功率が下がる
Appraiser の役割は “この PC が次のバージョンにアップグレードできるか？” を事前に評価すること。
無効化すると：
  - 互換性チェックが行われない
  - ドライバ・アプリの非互換を事前に検知できない
  - アップグレード中に初めて問題が発覚し、ロールバックする可能性が増える
  - 大規模環境（1000台）では、アップグレード失敗台数が増えるリスクがある。

- リスク②：Microsoft が提供する「互換性ブロック」の恩恵を受けられない
Microsoft は Feature Update の際に、「このドライバが入っている PC はアップグレードを止める」という Safeguard Hold（保護ブロック） を配布している。
Appraiser を無効化すると：
  - Safeguard Hold の判定に必要なデータが送られない
  - 本来ブロックされるべき PC がアップグレードを開始してしまう可能性がある
  - 結果としてアップグレード失敗や不具合発生のリスクが上がる。

- リスク③：Update の適用可否判断が遅くなることがある
Appraiser は更新プログラムの互換性評価にも関与しているため、無効化すると 更新のスキャン時間が長くなる ケースがある。
特に Feature Update 周りで顕著。

- リスク④：将来の Windows Update の挙動が “予測しづらくなる”
Appraiser は Windows Update の内部ロジックの一部なので、無効化すると Microsoft の想定外の状態になることがある。
  - 一部の更新が “適用不可” と誤判定される
  - 更新の提供タイミングがずれる
  - Windows Update のログに警告が増える
  - トラブルシューティングが難しくなる。
