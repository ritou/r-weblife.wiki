## Backplane Protocol 3.0 Draft 12 を理解するためのメモ

[Backplane Protocol 2.0 ? Draft 12](http://backplanex.com/specification-documents/backplane-protocol-2-0-draft-12/)

### Abstract

BackplaneプロトコルはWebページ内の3rdパーティーJavaScriptコンポーネント間で容易なメッセージ交換とイベント通知を行うフレームワークである。

### 1. Introduction

あとで

### 2. Definitions

* Web Page : Webリソースから取得され、エンドユーザーのWebブラウザから呼び出されるドキュメント
* Widget : Web Pageから参照され、エンドユーザーの3rdパーティー JSコンポーネント
* Backplane Client : 情報交換のためにBackplaneフレームワークを利用するエンティティ
* Backplane Message : Backplane Client間のコミュニケーションの集合を表現しているJSONオブジェクト
* Message Identifier : Backplane Serverによって"since"取得メカニズム経由でBackplane Messageを識別し参照することを目的としてアサインされるユニークな文字列
* Backplane Header : Backplane Messageのpayloadフィールド以外
* Backplane JavaScript API : WidgetによりBackplane Messageを初期化しsubscribeするために利用するJS API
* Backplane JavaScript Library : Backplane JS APIの実装
* Backplane Server API : Backplane ClientがBackplane Messageを送ったり取得したりするServer API
* Bus : それぞれが対話するBackplane Clientの論理的なグループ
* Channel : 1つのセッションとWeb Pageを通してエンドユーザーと対話しているBackplane Clientに割り当てられたバスのBackplane Messageのサブセット
* Message Sequence : Backplane Serverが受け取った順番どおりで特定のフィルタ基準にそった(?)Backplane Messageの集合
* Message Age : Backplane MessageがBackplane Serverにより取得されてからの時間

### 3. Overview

構成要素(登場人物)

* Backplane Server
* Backplane JS Library
* Widgets that act Backplane Clients
* Widgets' server-side counterparts that act as Backplane Clients

別ページの図が参考になるかもしれない。
![Components](http://backplanex.com/wp-content/uploads/2012/02/bpp-tech-diagram2.png)

Backplane ServerはBackplane Clients間のメッセージ送受信において独立したorchestratorであり、複数の独立したBusを供給する。
全てのBackplane ClientsとServerは同じBusを共有しなければならない。
特権的なアクセスレベルで動作するBackplane ClientsはServerに彼ら自身を認証するためのパスワードを必要とする。(client secret的なものか？)

### 4. Trust

Backplaneフレームワークは以下のようなトラストリレーションシップの元で動作することを目的としている。
これらの仮定が守られなければいくつかのセキュリティ問題が起こりえる。

* エンドユーザーはWeb Pageのオーナー(と間接的に全てのWidgetsのオーナーを)がブラウザを攻撃/悪用しないことを信用している。
* Web Pageオーナー(と間接的にエンドユーザー)は全てのWidgetオーナーがBackplane frameworkを他のWidgetsになりすまして自らが扱うことのできない情報を取得しようとしたりなどのアビューズをしないことを信用する。
* Web Pageオーナー(と間接的にエンドユーザー)とWidgetオーナーはBackplane Server APIとJS API実装がこの実装に従うことを信用する。
* Web Pageオーナー(と間接的にエンドユーザー)はWeb Page上のコンテンツがWidgetやBackplane フレームワークを攻撃しないことを信用する。これはいかなる目的においても(Widgetの一部ではないJSも含む)全てのJS読み込みがインクルードされなければならない。
* Backplane ClientsはBusオーナーとBusを通して受け取ったBackplane Messagesの確実性を信用します。例えば、全てのBackplane Clientがオーナーによってポストされる権限の許可を得たこと。

### 5. Access Level

WebブラウザとWebサーバーで動作するアプリケーションの著しく異なるセキュリティ能力を考慮して、RegularとPrivilegedの２つのセキュリティレベルが定義されている。(Public vs Privateみたいな話?)

Token Endpointから取得したAccess Tokenを用いてGet Message Endpointからメッセージを取得するときにそれぞれのAccess Levelは行使される。

Access TokenはBearer Tokenで表現される。
Backplane Serverは全てのリクエストでAccess Tokenを検証してそれに穂もづいたAccess Levelを特定する。

* Regular Access : Webブラウザ内で動作するBackplane Clientに与えられる。
* Privileged Access : Webブラウザ内で動作しないBackplane Clientに与えられる。

Backplane ServerはAccess LevelがRegular Accessだった場合のみクエリパラメータへの指定を許可し、Regular Access LevelのClientにはBackplane Message Headersのみを生成する。

Plivileged AccessレベルがあるBackplane ClientはBusオーナーからのAuthorization Credentialsを取得することで次の処理が可能。

* Busに送られた全てのBackplane Messageを取得
* ChannelにBackplane Messageをポスト

(なんらかの方法で)登録されたBackplane Clientは以下の方法でPlivileged Access Levelの認可を得なければならない。

* Backplane Server 管理者から : 仕様の範囲外
* Backplane Serverから提供される管理インターフェースを通してBusオーナーから : 仕様の範囲外

(Authorizationについては次に書いてある。)

### 6. Discovery, Registration and Authorization

機能のセットアップのために、Busオーナー、Server、Plivileged Accessを必要とするClientは次のような予備インタラクションを実行しました。

* Backplane ClientはRegistrationのためにBackplane ServerのエンドポイントをDiscoveryしなければならない
* Backplane ClientはBackplane Serverに登録しなければならない
* BusオーナーはBackplane ClientについてPrivileged Accessを認可しなければならない

DisoveryはDynamicとStatic、RegistrationはDynamic, Static, Manualがある。

(詳細はあとで)

Authorizationではbackplane ClientはOAuth 2.0のAuthorization Code Grantを利用しても良い。Backplane ServerはAuthorization Code Grantをサポートすべき。

Backplane Serverは少し改修したAuthorization Code Grantを利用。
Backplane Clientが特定されてBusオーナーが認可のためにBusを選択したら、Backplane Serverはcodeを生成してunsolicited OAuth Authorization Responseをredirect_uriに送る。

Unsolicited OAuth Authorization Responseには、bp_token_endpointにBackplane ServerのToken Endpointが指定される。(なぜ？)
Backplane ClientはOAuth 2.0のAuthorization Code Grantのフローを続ける。

### 7. Padded Responses



### 8. Buses

### 9. Channels

### 10. Backplane Messages

### 11. Message Retention

### 12. Message Sequences and Retrieval

### 13. Backplane Server API

### 14. Backplane JS API

### 15. Security Considerations

あとで
