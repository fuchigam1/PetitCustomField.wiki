# 概要
PetitCustomField プラグインは、ブログ記事に入力欄を追加できるbaserCMS専用のプラグインです。

* プチ・カスタムフィールド設定管理: 利用するカスタムフィールドをコンテンツ毎（ブログ毎）に管理できます。
* プチ・カスタムフィールド管理: コンテンツ毎のカスタムフィールドの並び順、所属コンテンツの編集ができます。
* プチ・カスタムフィールド編集管理: カスタムフィールド内容を編集できます。


* master ・・・最新版
* dev・・・開発版（baserCMS3系）


## なにができるの？
* ブログ記事に任意のURLを設定できる
 * リンクの別窓指定ができる
 * ブログ記事のタイトルのみを表示できる（リンクなし機能）
* ブログ毎にオプショナルリンクの利用有無を設定できる

## インストール
1. 圧縮ファイルを解凍後、BASERCMS/app/Plugin/PetitCustomField に配置します。
2. 管理システムのプラグイン管理にアクセスし、表示されている PetitCustomField プラグイン をインストール（有効化）して下さい。
3. プチ・カスタムフィールド設定一覧画面にアクセスし、利用するコンテンツ毎に有効化します。
4. プチ・カスタムフィールド設定一覧画面の「新規追加」よりフィールドを追加します。
5. フィールド追加後、ブログ記事の投稿画面にアクセスすると、入力項目が追加されてます。


## 使い方
公開側での利用サンプルは以下のエレメントを参照してください。

* /PetitCustomField/View/Elements/petit_blog_custom_field_block.php

プチ・ブログカスタムフィールド設定画面では、ブログ別に以下の設定を行う事ができます。

* プチ・カスタムフィールドの利用の有無を選択できます。
* プチ・カスタムフィールドの表示位置を選択できます。


### 関連URL
* http://project.materializing.net/projects/optional_link/issues/index
* [Cake Development Corporation](http://cakedc.com): ListBehavior
* [DerEuroMark](http://www.dereuromark.de/): KeyValueBehavior
