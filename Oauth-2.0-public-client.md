# Public Clientの扱い
***

OAuth 2.0においてPublic Clientをどう扱うかについて自分の考えを残しておく。  

## Public Clientとは

[OAuth 2.0 Specの2.1.Client Types](http://tools.ietf.org/html/rfc6749#section-2.1)で説明されている。

> Clients incapable of maintaining the confidentiality of their
> credentials (e.g., clients executing on the device used by the
> resource owner, such as an installed native application or a web
> browser-based application), and incapable of secure client
> authentication via any other means.

一言で「client_secretを安全に保管できない環境で動作するアプリケーション」などと説明されることが多い。    
これらのPublic Clientの中にもいくつかの特徴を持つアプリケーションが存在し、それぞれに適しているGrant Typeがあるように思っている。  

## JSアプリ : Public Client + Implicit Grant

実はあまりOAuth 2.0を用いたJSアプリというものを意識したことがないので誰かと議論したい点ではある。  
今は亡き(まだ亡くなってない？)Twitter @anywhereのようなものをイメージする。  

### 登場人物

* サービスA : OAuth 2.0に従い**APIアクセスを提供している**サービス。JS SDKも提供している  
* サービスB : JS SDKを用いてユーザーにサービスAのリソースにアクセスさせる(書き込みなど)。 **特にサービスB自体はリソースアクセスの必要なし**  
* ユーザー : サービスB上でサービスAの機能を使いたい人  

### シナリオ

サービスB自体はリソースアクセスの必要がないため、**アクセストークン受け渡しにフラグメントを利用してサーバーにログが残らない** Implicit Grantを選択する。  
Token Info APIとして発行先のclient_id検証用のAPIを定義している。  

* サービスBの開発者はSDKを呼び出す数行のコードを自らが管理しているサービスに張り付ける。このときclient_idを指定し、redirect_uriも事前にサービスAに登録してあるものを指定する
* ユーザーアクションにより、OAuth 2.0のAuthorization Requestが送られる(response_type=token)
* ユーザー同意の後、サービスAはredirect_uriにフラグメントとしてAccess Tokenを受け取る
* (SDKはそのAccess Tokenを用いてToken Info APIにアクセス、正しいClient(自分自身)に発行されたことなどを確認)
* リソースアクセス

### 課題

* サービスBへの認証とかしてないのに、Access Token置換攻撃への対策は必要? : 単純にサーバーAのリソースにアクセスしているだけなら不要という意見もあると思うが、「clientからしたら有効なAccessToken欲しいだけかもしれないけど、Serverからしたら他のとこに発行したやつ使えるのって気持ち悪いじゃん？」ぐらいの感覚で書いている。
* 少ししか使えないの？Token Refreshは不要？ : ブラウザなら同意画面を出さないAuthorization Requestなどを用いてAccess Tokenを更新できるかも。OAuth 2.0の仕様に定義されてはいない。

## モバイルアプリ/ネイティブアプリ : Public Client + Authorization Code Grant(no client_secret)

### 登場人物

* サービスA : OAuth 2.0に従い **APIアクセスを提供している** サービス。iOS/Android SDK(公式アプリ使ってたり使ってなかったり)も提供している
* サービスC : SDKを用いてユーザーにサービスAのリソースにアクセスさせるアプリケーションを開発
* ユーザー : サービスCのアプリを利用

### シナリオ

JSアプリとは異なり、カスタムURIスキームにはクエリパラメータがついていても特に問題にならない＝フラグメント必須という条件がなくなると考えられる。  
この条件において、Access Token置き換え問題対策を考える。  
JSアプリ向けにToken検証APIを提供するならImplicitでいいのではという意見もあると思う。たしかにそれほど大きな違いはない。  
Implicit+Token検証APIではAccess Token発行後にclient_idの値を検証するが、client_secretなしのAuthorization Code FlowではAccess Token発行時にclient_idをチェックするぐらいである。  
**開発者が意識せずにclient_idの検証ができるという点から** 、Authorization Codeの利用を推す。

* サービスCの開発者はSDKを呼び出す数行のコードを自らが管理しているアプリに張り付ける。このときclient_idを指定し、redirect_uriも事前にサービスAに登録してあるものを指定する。
* ユーザーアクションにより、OAuth 2.0のAuthorization Requestが送られる。(response_type=code)
* ユーザー同意の後、サービスAはredirect_uriにクエリパラメータとしてAuthorization Codeを付加する
* SDKはそのAuthorization CodeとClient IDを用いてAccess Tokenを要求する(client_secretは空白)
* SDKはレスポンスに含まれるAccess Tokenを取得して利用

### 課題

* カスタムURIスキームの信頼性 : 同じ値を利用するアプリがいたらどうなるか、などの解はまだ持っていない
* Client Authenticationの強度低下 : client_idのみでAccess Tokenを取得できるという意味ではImplicitと同レベル。公式アプリを母艦にするタイプならAndroidのパッケージ署名などで少し制限できる
* クエリパラメータにAuthorization Codeを指定する是非 : HTTPのURLと異なり、カスタムURIスキームなら問題ないと考えている

## Client Authenticationの認証強度

* client_idのみの認証となる
* なりすましをふせぐためにServer側ができることは、利用できるredirect_uriを制限すること

## Secret漏えいのリスク

HTTPS通信の監視やリバースエンジニアリングでclient_secretを抜かれた場合、そのclient_secretを用いて何ができるかがリスクとなる。

* 盗んだClientになりすまし悪さして信用を奪う？ → redirect_uriの制限が緩かったりすれば可能かも
* Client Credentials Grant対応APIを利用 : 解析系のAPIやユーザー管理などを提供していた場合、利用可能になる
* (ないとは思うが仮に)client_idとclient_secretをサービスCのバックエンドに送りアクセス元の認証を行い、データを引っ張ったりしていたらそこもやられる。

## ここまでを踏まえたClient Credentialsの発行/管理方法

Client Credentials Grantを利用するAPIがある場合は以下のようにすべきと考える。
* Public Clientにはclient_secretを発行せず、Client Credentials Grant対応APIにはアクセスさせない(Token EndpointでAccess Tokenを発行しない)
* Googleのように一つの"Project"配下にPublic, PrivateなClientをいくつかぶら下げ、PrivateなClientのみにClient Credentials Grant対応APIを提供する形式にする

Client Credentials Grantを利用するAPIがない場合はclient_secret<s>の有無はあまり気にしなくてもよい</s>が漏洩しても直ちに命に影響は無い。

##まとめ

今のところこんな感じが良いのではと思っている。

* JSアプリ : Implicit Grant（必要ならば + Token検証API)
* モバイル/ネイティブアプリ : client_secretなしのAuthorization Code Grant 