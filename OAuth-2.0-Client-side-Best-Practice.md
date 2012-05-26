# OAuth 2.0において、Client側で気を付けなければいけないこと

参考:
* [https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-threatmodel/]
* [https://datatracker.ietf.org/doc/draft-ietf-oauth-v2/]

あえて細かくClient Type(public, confidential)単位の記述をしていないが, 今後整理するかもしれない.

***

## Client Credentialの管理

### モバイルアプリケーションなどの"public"なクライアントにおいて、Client Credentialsをソースコードもしくは配布するソフトウェアパッケージにバンドルされるリソースに含まない

リバースエンジニアリングなどによりアクセスされる可能性がある.
また, ソースコードやバイナリ中のClient Credentialは簡単に修正/破棄できない.

### Secretを安全に保管できないpublicなClientでは, Client Secretを利用しない

リソースを利用したいServerがImplicit Grant Typeに対応していれば, それを利用する.

### 安全なストレージにClient Secretを保存する

Client Secretを扱うアプリケーションは, 他のアプリケーションからアクセス不可能な領域に保存する.
WebServerの場合, Configファイルなどには標準的なWebサーバーのセキュリティ対策を実施する.

## Tokenの管理

### 安全なストレージにAccess Token, Refresh Tokenを保存する

Access Tokenを他のアプリケーションからアクセス不可能な領域に保存する.
WebServerでRefresh Tokenを扱う場合も同様に扱う.

### Access Tokenのexpireをハンドリングする

有効期限が切れたAccess Tokenをリソースサーバーに送信しない.

## Authorization Requestの作成, 送信

### scopeパラメータの値は必要最小限のリソースを指定する

アプリケーションは必要なリソースのみにアクセスする.
過剰なスコープ要求は, ユーザーの混乱だけではなく, Token漏えい時などのリスク増加につながる.

### 現在のSessionと紐づけたstateパラメータを利用する

stateパラメータは認可サーバを通して引き回され, redirect_uriに付与される.
HTMLフォームにおけるCSRF対策としてのトークンと同様に, stateパラメータの値を現在のSessionと紐づけた推測不可能な文字列とすることでredirect_uriに対するCSRF対策として利用する.
Authorization Responseを用いたリプレイアタックへ対策を行うにはワンタイム性を持たせる必要がある..

## Authorization Responseの処理

### redirect_uriにはHTTPSを利用する

### 現在のSessionとstateパラメータの組み合わせをチェックする

同一Session内でAuthorization Requestが生成されたことを確認する.
確認できなかった場合は, CSRF攻撃の可能性があるため, 処理を続けない.
さらに, リプレイアタックの対策をする場合は同一のstateパラメータの複数回利用を許さない作りが必要.

### オープンリダイレクタとして利用されないようにする

redirect_uriの処理の後に別のURLに遷移させる際は, 許可されたURLであることを確認する.
オープンリダイレクタとして外部のURLにリダイレクトされることを防ぐ.

## Access Token Requestの作成, 送信

### Token EndpointのSSL証明書のチェックを必ず行う

悪意のある偽の認可サーバーにClient Credentialを送信することを防ぐ

### Client AuthorizationにはHTTP Authorization Headerを用いる

プロキシ, キャッシュ, アクセスログの観点からHTTP Authorization Headerを利用する.

## Access Token Responseの処理

(TBD)

## Refresh Token Requestの作成, 送信

### Token EndpointのSSL証明書のチェックを必ず行う

悪意のある偽の認可サーバーにClient Credential, Refresh Tokenを送信することを防ぐ

### Client AuthorizationにはHTTP Authorization Headerを用いる

プロキシ, キャッシュ, アクセスログの観点からHTTP Authorization Headerを利用する.

## Refresh Token Responseの処理

(TBD)

## リソースアクセス

### Resource EndpointのSSL証明書のチェックを必ず行う

悪意のある偽の認可サーバーにClient Credential, Refresh Tokenを送信することを防ぐ

### Access Tokenの指定にはHTTP Authorization Headerを用いる

プロキシ, キャッシュ, アクセスログの観点からHTTP Authorization Headerを利用する.

## その他

### 可能な限りユーザーのCredentialを扱わない

Resource Owner Password Credentials Flowはなるべく利用しない