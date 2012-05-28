# OAuth 2.0において、Server側で気を付けなければいけないこと

参考

- https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-threatmodel/ 
- https://datatracker.ietf.org/doc/draft-ietf-oauth-v2/

※Server側はClient側以上にいろんな意見があると思うのでどこかで話し合いたい

***

## Client情報の管理

### "public"なClientと"confidential"なClientに対するポリシーを分ける

- 利用できるGrant-Type(response_type)
- 利用できるScope

TBD : "confidential(WebServerでOAuth使ってる)"かつ, "public(モバイルアプリもある)"なClientの扱い

### モバイルアプリケーションなどの"public"なクライアントには"Client Secret"を提供しない

Client Secretを利用しないImplicit Grant Typeを提供する.

### Client Secretのリセット機能を提供する

Client Secretの漏えいが疑われた際など, Client開発者がClient Secretの値をリセットできるようにする.
TBD : Client IDのリセット機能も必要？

### Client登録時にredirect_uriを登録させる

一つまたは複数のredirect_uriを登録させ, Authorization Endpointではその値とマッチするかを検証する.

- 意図しないサービス/アプリケーションにAuthorization Responseを渡すことを防ぐ
- Authorization Endpointをオープンリダイレクタとして利用されないようにする

### Client登録時にポリシーURLを登録させる

- 各種トークンの管理方針やアクセスしたリソースの利用方針など
- Consent Pageでユーザーに表示する

TBD : できれば同意した時点のポリシーを保存しておいてあとから確認できる方が良いんだろうけど

### ユーザーがClientを認識/確認できる情報を保存する

主にユーザーにConsent Pageで表示する.

- サービスのURL
- 開発者/運営者情報
- コンタクト先

TBD : この情報が正しいことはどうやって確認する？信用だけでは悪意のあるClientアプリが増殖するだけでは？

## Tokenの管理

### Refresh/Access TokenをDBなどに保存する際はハッシュ値を用いる

発行済のRefresh Token/Access Token文字列はそのまま保存せず, ユーザーのパスワードと同様にハッシュ値を保存する. 
DBに不正にアクセスされてAccess Token一覧が抜かれることなどに対する対策.
リクエストを受けた場合はそのハッシュ値を計算してマッチするものをチェックする.

### Refresh/Access Tokenに適切なScope設定を行う

- Grant Type : センシティブなリソースはAuthZ Code Flowに限定など
- Clientの特性 (confidential/public)
- リソースの特性 : センシティブなリソースは特定Clientに限定など
- リソースオーナーの設定 : ユーザーが選択できるようにする
- 上記組み合わせ

FacebookのOAuthだと必須のScopeと任意のScopeが決められていて任意の方をユーザーが外すことができる.
必須/任意はClientが指定し, 任意のものをユーザーに判断させるのが良いのではないかと思う.

### RefreshToken/AccessTokenはclient_id, scopeと紐づける

### RefreshToken/AccessTokenにexpireを設定する

TBD : Refresh TokenのexpireもToken Endpointから返すのが良いと思うが仕様がそうなっていない.

### Token文字列にランダム文字列を利用する場合, 高エントロピーとする

Token推測攻撃を防ぐため.

### Token文字列にデータを含み, 改ざんや偽のToken対策をとりたいときには署名付きのTokenを利用

TBD : ここもう少し細かく書きたい

### Token文字列にデータを含み, プライバシー的な理由や外部に公開できない値を含む場合はEncryptしたTokenを利用

TBD : ここもう少し細かく書きたい

### Access Tokenの有効期限を短くする

Bearer Tokenの場合, HTTPSで流れるとはいえ署名なしで文字列そのものを用いてリソースにアクセスできるため.

### ユーザーにRefresh Tokenとそれに紐づく全てのAccess Tokenを無効化する機能を提供する

無効か(Revoke)させる画面などを用意

## Authorization Requestの処理

### Consent Pageではクリックジャッキング対策のために, X-Frame-Options HTTP レスポンスヘッダを利用する

状況に応じてDENY/SAMEORIGINのどちらかを指定する.

### 古いブラウザのクリックジャッキング対策として, JavaScriptのフレームバースティングなコードを挿入する.

JS有効時のみ効果があることに注意

### Authorization EndpointをHTTPSで提供する

偽の認可サーバーへの誘導対策

### client_idとredirect_uriの組み合わせを検証する

事前に登録されているredirect_uriのみ許可する

### ユーザーへの説明を行う

- 今何が起こっているか
- 同意するとどのような結果になるか
- 無効化の方法

### ユーザにClientの特性を検証してもらう

Webサービス名, 要求するScopeなど, まっとうなClientであることを検証してもらう

### Authorzation Codeとclient_id/redirect_uriを紐づけ

Access Token Requestを受けた際に検証する

## Access Token Requestの処理

### Authorization EndpointをHTTPSで提供する

偽の認可サーバーへのClient Credential漏洩防止

### 一度処理が完了したAuthorization Codeは無効化する

同一Authorization Response(リプレイアタック)をClientに送られたときの対策.

## Refresh Token Requestの処理

### Refresh Tokenを用いてAccess Tokenを要求する際に, Scope範囲の制限ができるようにする

Clientのユースケースによって必要なScopeが変わる場合がある.

### Refresh Tokenに利用回数の制限を付ける

リソース枯渇を狙い, Access Token Requestを大量に送る攻撃への対策

### Refresh Tokenのローテーションを実施する(ワンタイムRefresh Token)

Refresh Tokenが漏洩し複数のデバイス/アプリから利用されることへの対策として, Refresh TokenによりAccess Tokenを取得する際に新たなRefresh Tokenを配布する.
TBD : これ必要か

## リソースアクセスの処理

### Access Tokenに利用回数の制限を付ける

Access Tokenを盗まれた際の不正利用の被害をおさえるため, Access Token単位に利用回数の上限を設定する.
ただし, 提供しているリソースの特性にも依存する気がする.

## その他

### なるべく, Resource Owner Password Credentials Flowを提供しない

ID/PWを自サービスの公式アプリ/Webサイト以外で入力するなという啓蒙ができる.
