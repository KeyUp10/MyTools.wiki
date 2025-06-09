# Windows OS
### GodMode
[「Windows 10」の隠し機能「GodMode」を使えるようにする方法](https://japan.zdnet.com/article/35070320/)
1. 「Windows 10」のデスクトップ上で右クリックし、「New > Folder」（「新規作成(X) > フォルダー(F)」）を選択する。
2. フォルダ名として「GodMode.{ED7BA470-8E54-465E-825C-99712043E01C}」を入力する。
3. ENTERキーを押す。(フォルダ名とアイコンの形状が変わる)
4. アイコンをダブルクリックすると、40種類におよぶ設定カテゴリが表示されたGodMode画面が表示される。

### WindowsServer2019ローカライズ手順

[WindowsServer2019ローカライズ手順.pdf](https://github.com/user-attachments/files/19722639/WindowsServer2019.pdf)

[Windowsのデータ消去機能ではどこまで消去できる？](https://soho-jp.com/windows_function_dataerase/)
![image](https://github.com/user-attachments/assets/8ba2ecad-279c-48c1-ab8e-6cd0661702c3)

[PCのデータ消去](https://shopping.geocities.jp/lenovo/seo/articletop/pc/data-clear.html)

![image](https://github.com/user-attachments/assets/7e3377b6-5c93-478e-943a-cd9dd0146b78)

[パソコン操作のストレスを軽減、まずはWindowsのスタートメニューを整理しよう](https://xtech.nikkei.com/atcl/nxt/column/18/03163/041100001/)

![Windows11_スタート画面](https://github.com/user-attachments/assets/dff56cb0-7f6e-448d-a914-76268648160d)

[Windows11の自動変換をオフにする方法](https://jp.ext.hp.com/v-ivr/common/os-howto/faq/94/)

Outlookで作成した会議に参加者を追加する

### **手順（Windows版 Outlook）**
1. **Outlookを開く**  
   Outlookの「カレンダー」ビューを開きます。

2. **会議を開く**  
   追加したい会議をダブルクリックして開きます。

3. **参加者を追加する**  
   - 「宛先」または「出席者」欄に、新しく招待したい参加者のメールアドレスを入力します。  
   - 「必須」または「任意」の出席者として追加できます。

4. **更新を送信する**  
   「送信」または「更新」ボタンをクリックすると、新しく追加した参加者に招待が送信されます。

### **補足**
- 会議の変更を通知する場合、既存の参加者にも更新通知が送られることがあります。
- 参加者の追加だけでなく、日時や場所の変更も同様の手順で行えます。
- Microsoft Teams連携の会議であれば、Teamsアプリからも参加者を追加できます。

Teamsのリンクを鍵付きにする

### **Teams会議リンクを鍵付きにする方法**
1. **Outlookで会議を開く**  
   - Outlookの「カレンダー」ビューから、該当のTeams会議を開きます。

2. **Teams会議オプションを開く**  
   - 会議の詳細画面で「Teams会議オプション」をクリックします。  
   - または、会議招待メールのリンクから「会議オプション」を開くこともできます。

3. **アクセス制限を設定する**  
   - 「ロビーをバイパスできるユーザー」を **「自分のみ」** に設定すると、主催者が許可したユーザーのみが参加できます。  
   - 「発表者の権限」を **「自分のみ」** にすると、参加者は発表や画面共有ができなくなります。  
   - 「会議への参加を許可するユーザー」を **特定のユーザーのみ** に制限することで、鍵付きの会議リンクになります。

4. **設定を保存し、会議を更新する**  
   - 設定を変更したら「保存」をクリックし、会議の更新を送信します。

この方法で、Teams会議のリンクを鍵付きにし、許可されたユーザーのみが参加できるようになります。  
[Microsoftの公式サポート](https://support.microsoft.com/ja-jp/office/microsoft-teams%E3%81%A7%E3%83%81%E3%83%BC%E3%83%A0%E3%81%AB%E5%8F%82%E5%8A%A0%E3%81%99%E3%82%8B%E3%81%9F%E3%82%81%E3%81%AE%E3%83%AA%E3%83%B3%E3%82%AF%E3%81%BE%E3%81%9F%E3%81%AF%E3%82%B3%E3%83%BC%E3%83%89%E3%82%92%E4%BD%9C%E6%88%90%E3%81%99%E3%82%8B-11b0de3b-9288-4cb4-bc49-795e7028296f)

## タスクスケジューラを使用して指定した時刻にエクスプローラで所定のフォルダを開く(例: C:\Users\Documentsフォルダを開く)
- 「プログラム/スクリプト」: explorer.exe
- 「引数の追加」: C:\Users\Documents

## Microsoft Defender for Endpoint
アラートの重大度

重大度

高 (赤) 
- 高度な永続的な脅威 (APT) に関連してよく見られるアラート。 
これらのアラートは、デバイスに与える可能性のある損害の重大度が高いため、リスクが高いことを示します。
たとえば、資格情報盗難ツールのアクティビティ、グループに関連付けられていないランサムウェア アクティビティ、セキュリティ センサーの改ざん、人間の敵対者を示す悪意のあるアクティビティなどがあります。

中 (オレンジ) 
- 高度な永続的脅威 (APT) の一部である可能性がある、エンドポイント検出と侵害後の動作からのアラート。 
これには、攻撃段階の一般的な動作、異常なレジストリの変更、疑わしいファイルの実行などが含まれます。
内部セキュリティ テストの一部である場合もありますが、高度な攻撃の一部でもある可能性があるため、調査が必要です。

低 (黄色) 
- 一般的なマルウェアに関連する脅威に関するアラート。 
たとえば、hack-tools、探索コマンドの実行、ログのクリアなどのマルウェア以外のハッキング ツールは、多くの場合、組織を対象とする高度な脅威を示していません。 
また、organization内のユーザーによる分離されたセキュリティ ツールのテストからも発生する可能性があります。

情報 (灰色)
- ネットワークに有害と見なされない可能性があるが、潜在的なセキュリティ問題に対する組織のセキュリティ認識を促進できるアラート。

Microsoft Defender ウイルス対策 (Microsoft Defender AV) と Defender for Endpoint アラートの重大度は、異なるスコープを表しているため、異なります。 

Microsoft Defender AV の脅威の重大度は、検出された脅威 (マルウェア) の絶対重大度を表し、感染した場合に個々のデバイスに潜在的なリスクに基づいて割り当てられます。
Microsoft Defender for Endpoint アラートの重大度は、検出された動作の重大度、デバイスに対する実際のリスク、および最も重要なのは組織に対する潜在的なリスクを表します。

Microsoft Defender AV によって検出された脅威を対象とする Defender for Endpoint アラートの深刻度は、
脅威がデバイスに感染せず、実際の損害がなかったため "通知" として分類されます。

実行中に商用マルウェアに関するアラートが検出されましたが、Microsoft Defender AV によってブロックおよび修復されたアラートは、
個々のデバイスに何らかの損害を与えた可能性がありますが、組織の脅威を引き起こさないため、"低" に分類されます。

実行中に検出されたマルウェアに関するアラート。
個々のデバイスだけでなく、最終的にブロックされたかどうかにかかわらず、organizationに脅威を与える可能性があるアラートは、"Medium" または "High" にランク付けされる可能性があります。

ブロックまたは修復されなかった疑わしい動作アラートは、同じ組織の脅威に関する考慮事項に従って、"Low"、"Medium"、または "High" とランク付けされます。

【Microsoft セキュア スコアについて】
Microsoft Defender ポータルの 露出管理 ツールの一部です。セキュリティ スコアの推奨事項に従うことで、組織を脅威から保護できます。 
組織は Microsoft Defender ポータルの一元化されたダッシュボードから、Microsoft 365 の ID、アプリ、デバイスを監視してセキュリティを改善できます。

【セキュア スコアに含まれる製品】
現在、次の製品が推奨されています。

Microsoft Defender for Office
Exchange Online
マイクロソフト エントラ ID
Microsoft Defender for Endpoint（エンドポイント用マイクロソフトディフェンダー）
Microsoft Defender for Identity
クラウドアプリ向けのMicrosoft Defender
Microsoft Purview 情報保護
Defender for Cloud Apps（クラウドアプリケーション用ディフェンダー）
Microsoft Teams
アプリ ガバナンス
Citrix ShareFile
Docusign
GitHub
Okta
セールスフォース
ServiceNow
SharePoint Online
ズーム

【スコアを改善するためのアクションを実行する】
[ 推奨されるアクション ] タブには、考えられる攻撃対象領域に対処するセキュリティに関する推奨事項が一覧表示されます。 
また、それら状態 (対処予定、計画済み、リスクの許容、サード パーティによる解決、代替の軽減策による解決、完了) も示されます。
すべての改善アクションを検索、フィルター処理、およびグループ化できます。

# Office PowerPoint
## いつも隣にITのお仕事 
[【保存版】実務でPowerPoint VBAを使いこなすための初心者向け完全マニュアル](https://tonari-it.com/powerpoint-vba-manual/)

・PowerPointのスライドショー中にレーザーポインターを表示するショートカット

  → 【 Ctrl + L 】

・このショートカットを押すとレーザーポインターが有効になり、

  マウスの動きに合わせてポインターが表示されます。

  レーザーポインターを非表示にするには、

 【 Escキー 】を押すことで通常のポインターに戻すことができます。

## PowerPoint最強資料のデザイン教科書
### Chapter 01
![リボン](https://github.com/user-attachments/assets/b07133ce-a411-4a99-b28d-dd19bdb6b95f)

### Chapter 02
[テキスト、フォント、箇条書き.pdf](https://github.com/user-attachments/files/19959477/default.pdf)

[インデント.pdf](https://github.com/user-attachments/files/19959479/default.pdf)

[タブ、行間、段落前後間隔、段組み.pdf](https://github.com/user-attachments/files/20022493/default.pdf)
