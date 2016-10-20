# NCMBにアプリを作ったら、データストアに以下のクラスを定義してください。

## ミッションクラスの定義

### クラス名
* missions

### 追加するフィールド名
* title ..............ミッション名称
* description      ...ミッションの説明
* category         ...ミッションのカテゴリ("food"/"game")
* start_datetime......ミッション開始日時（未使用）
* end_datetime　......ミッション終了予定日時（未使用）
* status    ...開催中の状態はactiveと文字列をセットしておく
* missionNo ..........ミッション番号（ミッションのユニークキー）
* tips      ..........ミッション達成へのヒント

## ニフティクラウドの設定

### 匿名設定（ncmbのダッシュボード上のアプリ設定、APIキーのすぐ下）
　　匿名会員の利用　　許可する　

### 公開ファイル設定（アプリ設定　> データ・ファイルストア）
　 HTTPSでの取得　　有効　


## ニフティクラウドのAPIキーなどを設定する

/www/js/challenger.js の内容を変更する

### APIキーを更新（ncmbのダッシュボード上のアプリ設定-基本から情報を取る）
    data.ncmb = new NCMB("4b88bd93e5559645c2bb49bf28d61955600bcba834647b2921be0e0b6d35349c","bc4389b1d9c193ce52772f59d6331f699a364a860826d4178e45ba3cb4334bb1");

　　順に、アプリケーションキー、クライアントキー

### baseURLを更新
    data.baasurlbase = "https://mb.api.cloud.nifty.com/2013-09-01/applications/J2MyTSYNctp6tx7e/publicFiles/";

　　ファイルストアの特定のファイルを見たら、大体わかる
　　（上記の「J2MyTSYNctp6tx7e」を、自分のmBaaSのURLに合わせる）

## ミッションの作成

### ミッションのレコード登録
* missionsクラス

### 追加するフィールド名
* title ..............ミッション名称
* description      ...ミッションの説明
* category         ...ミッションのカテゴリ("food"/"game")
* status    ...開催中の状態はactiveと文字列をセットしておく
* missionNo ..........ミッション番号（ミッションのユニークキー）
* tips      ..........ミッション達成へのヒント
* start_datetime......ミッション開始日時（未使用）
* end_datetime　......ミッション終了予定日時（未使用）

### ミッション用の画像登録
* ミッション説明用画像 ....ミッション番号-entry-syutsudai.png
* ミッション応援用画像 ....ミッション番号-entry-ouen.png
