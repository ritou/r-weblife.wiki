# Public Clientの扱い
***

OAuth 2.0においてPublic Clientをどう扱うかについて自分の考えを残しておく。  
すぐにImplicitの話をしてしまいがちだが少し落ち着く。  

## Public Clientとは

[OAuth 2.0 Specの2.1.Client Types](http://tools.ietf.org/html/rfc6749#section-2.1)で説明されている。

> Clients incapable of maintaining the confidentiality of their
> credentials (e.g., clients executing on the device used by the
> resource owner, such as an installed native application or a web
> browser-based application), and incapable of secure client
> authentication via any other means.

一言で「Credentialsを安全に保管できない環境で動作するアプリケーション」などと説明されることが多い。  
これらのPublic Clientの中にもいくつかの特徴を持つアプリケーションが存在する。

* JavaScript アプリケーション、ブラウザ拡張？ : Clientが管理していないWebサイト/サービス上で動作する場合があり、クエリパラメータなどでサーバーにデータを送りたくない
* モバイルアプリケーションなどのInstalled App : 呼び出すためにカスタムURIスキームがあるが、それを用いてもアプリに安全にデータを受け渡せる**とは言えない**

（他にも書きたい人がいたら編集するかritouまで一声かけてほしい）

これらのClientにはそれぞれ適しているGrant Typeが別れているように見える。

## JSアプリ : Public Client + Implicit Grant

実はあまりJSアプリというものを意識したことがないので誰かと議論したい点ではある。  
今は亡き(まだ亡くなってない？)Twitter @anywhereのようなものをイメージする。

### 登場人物

* サービスA : OAuth 2.0に従い**APIアクセスを提供している**サービス。JS SDKも提供している。
* サービスB : JS SDKを用いてユーザーにサービスAのリソースにアクセスさせる(書き込みなど)。特にサービスB自体はリソースアクセスの必要なし
* ユーザー

### シナリオ

* サービスBの開発者はSDKを呼び出す数行のコードを自らが管理しているサービスに張り付ける。このときClient IDを指定し、redirect_uriも事前にサービスAに登録してあるものを指定する。
* ユーザーアクションにより、OAuth 2.0のAuthorization Requestが送られる(response_type=token)
* ユーザー同意の後、サービスAはredirect_uriにフラグメントとしてAccess Tokenを受け取る
* SDKはそのAccess Tokenをパースし、Token Info APIにアクセス
* レスポンスからAccess Tokenが正しいClientに発行されたことを確認し、リソースアクセス

### 課題

* Token Info APIが必要 : Access Token置換攻撃への対策
* Token Refreshは不要？

## モバイルアプリ/ネイティブアプリ : Public Client + Authorization Code Grant

モバイルアプリケーションなどの場合は安全にAccess Tokenをやりとりできないなどの課題がある。
サーバーに送られたくないという要件は少ないように感じる。

### 登場人物

* サービスA : OAuth 2.0に従い**APIアクセスを提供している**サービス。iOS/Android SDKも提供している
* サービスC : SDKを用いてユーザーにサービスAのリソースにアクセスさせるアプリケーションを開発
* ユーザー : サービスCのアプリを利用

### シナリオ

* サービスCの開発者はSDKを呼び出す数行のコードを自らが管理しているアプリに張り付ける。このときClient IDを指定し、redirect_uriも事前にサービスAに登録してあるものを指定する。
* ユーザーアクションにより、OAuth 2.0のAuthorization Requestが送られる。(response_type=code)
* ユーザー同意の後、サービスAはredirect_uriにクエリパラメータとしてAuthorization Codeを付加する
* SDKはそのAuthorization CodeとClient IDを用いてAccess Tokenを要求する(Client Secret不要)
* SDKはレスポンスに含まれるAccess Tokenを取得して利用

### 課題

* TBD

## Secret漏えいのリスク
### Client Credentials Grant

漏えいしたClient ID/Secretを用いてClient Credentials Grant対応のAPIにアクセスできる。  
(あとで図を入れる)  

## Client Credentialsの発行/管理方法

* Client Credentials Grantを利用するAPIがある場合
** Public ClientにはClient Secretを発行せず、Client Credentials Grantにはアクセスさせない
** Googleのように一つの"Project"配下にPublic, PrivateなClientをぶら下げ、PrivateなClientのみにClient Credentials Grant対応APIを提供する
* Client Credentials Grantを利用するAPIがない場合
** Client Secret発行してもしなくてもどちらでも良い

