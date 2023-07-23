## 前提
DiraryはGraphQLを採用しています。

初めてGraphQLを触る方も多いと思うので、ここに解説や開発時に読んでおくと良さそうなドキュメントを掲載します。

ぜひ積極的にチャレンジしていきましょう！

## そもそもGraphQLとは？
>GraphQL (グラフキューエル、グラフQL) とは、[API (アプリケーション・プログラミング・インタフェース](https://www.redhat.com/ja/topics/api/what-are-application-programming-interfaces)向けのクエリ言語とサーバーサイドのランタイムの両方を指します。GraphQL は、クライアントがリクエストしたデータのみを返すことを優先します。

https://www.redhat.com/ja/topics/api/what-is-graphql

つまり、一言で表すとリクエストしたデータを返すのを便利にしてくれるアプリケーションです。

## バックエンドからフロントエンドにデータを返すこと
まず、これまでの開発でRailsのみのような開発をしていた方向けに説明します。  

Railsでは、ユーザーのリクエスト(URLにGETリクエストを送ったり、POSTリクエストを送ったり)に応じて、ルーティングのファイルが反応して、コントローラーの適切なアクションを行い、レンダリングしたビューを返すという流れがあったと思います。  

一方で、diaryのプロジェクトはバックエンドとフロントエンドが別々のアプリケーションで開発されています。

では、ユーザーからのリクエストがあった場合、どのようにデータを返せばいいのでしょうか？

例えば1つの方法として、RESTfulなAPIを設計してjson等のデータをフロントエンド側に返却することが挙げられます。Rails側で`/api/v1/book/#{book_id}`のようなエンドポイントにアクセスがあった場合、本のデータを取得してフロントエンドに返すといった感じです。

では、GraphQLではそれがどう変わるのでしょうか？

## GraphQLの場合
GraphQLの場合、大きな特徴として**エンドポイントの設計の必要がなくなります**上記のRESTfulなAPIの設計の場合、`/api/v1/book/#{book_id}`にアクセスがあったら...という情報をroute.rbなどに定義しなければなりません。

しかし、GraphQLを用いるとバックエンド側のAPIのエンドポイントは`/graphql`に統一されます。便利ですね。皆さんが開発に参加していただく場合、エンドポイントの設計や実装が不要になります。

また、もう1つの特徴として1度GraphQL（のQueryやMutation）を定義してしまえば、**フロント側で取得したいデータを定義して自由に取得でき**るという点が挙げられます。

例えば、本のデータを丸ごと返すGraphQLを作成しておけば、ある画面ではタイトルだけ、ある画面では筆者だけ、取得するといったことが可能です。

## 具体の実装手順
データの取得をしたい場合、それ以外の場合で分かれます。GETとPATCH、DELETE、POSTで分かれる感じですね。

### GET、データを取得する系の実装を行う場合
https://github.com/yuki-snow1823/diary/pull/17 こちらが参考になります。（時間のある時に解説加筆します）

### それ以外のデータを操作する系の実装を行う場合
https://github.com/yuki-snow1823/diary/pull/54/ こちらが参考になります。（時間のある時に解説加筆します）

### テスト設計
https://github.com/yuki-snow1823/diary/pull/73/ こちらが参考になります。（時間のある時に解説加筆します）


## 参考になるドキュメント
[GraphQL \- Welcome](https://graphql-ruby.org/). 
[Ruby on Rails & GraphQLの環境構築と実装](https://rightcode.co.jp/blog/information-technology/ruby-on-rails-graphql-environment-implementation-syain)