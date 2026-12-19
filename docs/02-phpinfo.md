---
title: phpinfo とは(攻撃の手がかりになる情報)
nav_order: 2
summary: phpinfo の画面に何が出るか、どの情報が攻撃の手がかりになるか、安全な確かめ方
keywords: [phpinfo, phpinfo(), PHP, PHP のバージョン, php.ini, サーバー情報, 情報漏えい, 情報の露出, セキュリティ, 攻撃, 脆弱性, Cookie, セッション, HttpOnly, 環境変数, パスワード, expose_php, X-Powered-By, disable_functions, display_errors, allow_url_fopen, open_basedir, サイトヘルス, Site Health, info.php]
checked: 2026-12-19
verified: 未確認
thirdparty: []
source:
  - https://www.php.net/manual/ja/function.phpinfo.php
  - https://www.php.net/manual/ja/ini.core.php
  - https://github.com/php/doc-en/blob/master/reference/info/functions/phpinfo.xml
  - https://github.com/php/doc-en/blob/master/appendices/ini.core.xml
  - https://github.com/WordPress/wordpress-develop/blob/trunk/src/wp-admin/includes/class-wp-debug-data.php
  - https://github.com/WordPress/wordpress-develop/blob/trunk/src/wp-admin/site-health-info.php
  - AI(Claude)が手元のテスト用 PHP 8.3 で試した(自分では未確認)
---

# phpinfo とは(攻撃の手がかりになる情報)

## 要点

- `phpinfo()` は、**サーバーの PHP の状態をまとめて表示する PHP の関数**。PHP のバージョン、設定の値、使える拡張機能、OS、ファイルの置き場所、HTTP ヘッダー、環境変数などが1つの画面に出る
- 攻撃する側から見ると、phpinfo の画面には**2種類の危ない情報**がある
  1. **そのまま盗まれる秘密**:見た人の Cookie(ログインのセッション)、Basic 認証のパスワード、環境変数に入れたデータベースのパスワードや API キー
  2. **弱点さがしのヒント**:PHP・OS・Web サーバーのバージョン、ファイルの置き場所、ゆるい設定(`allow_url_fopen` など)、入っている拡張機能
- WordPress でサーバーの状態を知りたいだけなら、**「ツール」→「サイトヘルス」→「情報」で見る**のが安全。phpinfo のファイルを置いたら、確かめたらすぐに消す

## phpinfo とは

PHP の公式マニュアルでは、`phpinfo()` は「PHP の現在の状態についての大量の情報を出力する」関数と説明されています。出力に含まれるものとして、次が挙げられています。

- PHP をコンパイルしたときのオプションと拡張機能
- PHP のバージョン
- サーバーの情報と環境
- PHP の環境、OS のバージョン、パス(ファイルの置き場所)
- 設定(php.ini など)の値。全体の値(Master)と、そのフォルダでの値(Local)の両方
- HTTP ヘッダー

マニュアルには、phpinfo は **EGPCS(環境変数・GET・POST・Cookie・サーバー)のデータをすべて含む**ので、デバッグに役立つ、とも書かれています。デバッグに役立つ情報は、攻撃する人にとっても役立ちます。

ふつうは、次の1行だけのファイル(よく `info.php` などの名前にされる)をサーバーに置き、ブラウザで開いて使います。

```php
<?php phpinfo(); ?>
```

### 出す情報をしぼる(引数)

引数に定数を渡すと、出す情報をしぼれます(公式マニュアルより)。

| 定数 | 値 | 出るもの |
|---|---|---|
| `INFO_GENERAL` | 1 | 設定のコマンドライン、php.ini の場所、ビルド日、Web サーバー、システム など |
| `INFO_CREDITS` | 2 | PHP の開発者の一覧 |
| `INFO_CONFIGURATION` | 4 | PHP の設定の値(Local と Master) |
| `INFO_MODULES` | 8 | 読みこまれている拡張機能と、その設定 |
| `INFO_ENVIRONMENT` | 16 | 環境変数(`$_ENV` と同じもの) |
| `INFO_VARIABLES` | 32 | EGPCS(環境変数・GET・POST・Cookie・サーバー)の定義済み変数すべて |
| `INFO_LICENSE` | 64 | PHP のライセンス |
| `INFO_ALL` | -1 | 上のすべて(引数なしのときはこれ) |

**秘密が出るのは、主に `INFO_ENVIRONMENT` と `INFO_VARIABLES` の部分**です(下の「どの情報が攻撃の手がかりになるか」)。

## どの情報が攻撃の手がかりになるか

### 1. そのまま盗まれる秘密

phpinfo の画面は、**ページを開いた人のリクエストの中身と、サーバーの環境変数をそのまま表示します**。

| 情報 | phpinfo のどこに出るか | なぜ危ないか |
|---|---|---|
| Cookie(WordPress のログイン Cookie `wordpress_logged_in_…` など) | `$_COOKIE['…']`、`$_SERVER['HTTP_COOKIE']` | ログインのセッションそのもの。盗まれると、パスワードなしでその人としてログインされるおそれがある |
| Basic 認証のユーザー名・パスワード | `$_SERVER['PHP_AUTH_USER']`、`$_SERVER['PHP_AUTH_PW']` | 管理画面などに Basic 認証をかけていると、そのパスワードが**平文で**表示される |
| 環境変数に入れた秘密(データベースのパスワード、API キー、メールの送信用パスワードなど) | 「Environment」の表、`$_SERVER['…']`、`$_ENV['…']` | サーバーやホスティングの設定で環境変数に秘密を入れていると、そのまま見える |
| GET・POST で送った値 | `$_GET['…']`、`$_POST['…']` | phpinfo のページに送った値が表示される |

AI(Claude)が手元のテスト用サーバー(PHP 8.3)で、ダミーの値を入れて試したところ、次のように**すべてそのまま表示されました**(自分では未確認)。

```
DB_PASSWORD                          dummy-secret-123        ← 環境変数
$_COOKIE['wordpress_logged_in_abc']  DUMMYSESSION            ← Cookie
$_SERVER['HTTP_COOKIE']              wordpress_logged_in_abc=DUMMYSESSION
$_SERVER['PHP_AUTH_PW']              dummypass               ← Basic 認証のパスワード
```

「Cookie は見た人自身のものだから、見られても困らないのでは?」と思うかもしれません。困るのは、次のような場合です(**マニュアル外の補足**。一般に言われていることで、自分では確かめていません)。

- **管理者がこの画面を開いて、スクリーンショットや画面の写しを人に渡したとき**:管理者のログイン Cookie が一緒に渡ってしまう
- **サイトに XSS(他人のスクリプトを動かされる弱点)があるとき**:ログイン Cookie には、ふつう HttpOnly という印が付いていて、JavaScript からは読めません。ところが、スクリプトから phpinfo のページを読みこむと、画面の中に Cookie が文字として出ているので、**HttpOnly の守りをすり抜けて Cookie を読まれる**おそれがある

### 2. 弱点さがしのヒント

これらは、それだけで乗っ取られるものではありません。ただ、攻撃する人が**「このサーバーには、どの手が効きそうか」をしぼりこむ**のに使えます。

| 情報 | phpinfo のどこに出るか | 攻撃する側の使いみち |
|---|---|---|
| PHP のバージョン | 画面のいちばん上、`PHP Version` | そのバージョンで知られている脆弱性を調べられる。古い版なら狙われやすい |
| OS・Web サーバーの種類とバージョン | `System`、`Server API`、`$_SERVER['SERVER_SOFTWARE']` | OS や Web サーバー(Apache・nginx など)の、知られている脆弱性を調べられる |
| ファイルの置き場所 | `$_SERVER['DOCUMENT_ROOT']`、`$_SERVER['SCRIPT_FILENAME']`、`Loaded Configuration File`(php.ini の場所)、`include_path` | 別の弱点(ファイルを読まれる弱点など)を使うときに、どのパスを狙えばよいかが分かる。`wp-config.php` の場所の見当もつく |
| サーバーの内部の IP アドレス・ホスト名 | `$_SERVER['SERVER_ADDR']`、`System` の行 | 外からは見えないはずの、内部のネットワークの手がかりになる |
| ゆるい設定 | `allow_url_fopen`、`allow_url_include`、`display_errors`、`open_basedir`、`disable_functions` など | 例:`display_errors` が On ならエラーで中身が漏れやすい。`open_basedir` が「no value」ならファイルの読める範囲がしぼられていない。`disable_functions` が「no value」なら、危ない関数も使える状態だと分かる |
| 入っている拡張機能とそのバージョン | 拡張機能ごとの表(`curl`、`openssl`、`gd`、`imagick` など) | 拡張機能やライブラリの、知られている脆弱性を調べられる |
| セッションの設定 | `session` の表(`session.save_path`、`session.cookie_httponly`、`session.cookie_secure` など) | セッションの保存場所や、Cookie の守りが弱い設定かどうかが分かる |

> 設定の見方の例は一般的なものです(**マニュアル外の補足**)。それぞれの設定の意味は、PHP の公式マニュアルで確かめてください。

### 3. phpinfo がなくても出ているもの

PHP のバージョンは、phpinfo を置かなくても、HTTP のヘッダー `X-Powered-By` で外に出ていることがあります。PHP の公式マニュアルによると、設定の `expose_php` は「サーバーに PHP が入っていることを外に知らせる。HTTP ヘッダーに PHP のバージョンを含む(例:`X-Powered-By: PHP/5.3.7`)」ものです。AI(Claude)が手元で試したときも、`X-Powered-By: PHP/8.3.6` が返ってきました(自分では未確認)。

php.ini を変えられるなら、`expose_php = Off` にすると、このヘッダーを出さなくなります。

## 安全にサーバーの状態を確かめる方法

### WordPress の「サイトヘルス」で見る(おすすめ)

WordPress の管理画面の「ツール」→「サイトヘルス」→「情報」タブで、PHP のバージョン、Web サーバー、主な PHP の設定(メモリの上限、アップロードできる大きさなど)、データベースの情報などが見られます。

- **ログインした管理者しか見られない**ので、phpinfo のファイルを公開の場所に置くより安全
- ファイルを作ったり消したりしなくてよい
- 「サイト情報をクリップボードにコピー」ボタンで、内容を写しとれる。WordPress のソース(`class-wp-debug-data.php`)を見ると、写しには **`private`(非公開)の印が付いた項目が入らない**ようになっている。印が付いているのは、データベースのユーザー名・ホスト・データベース名・テーブル接頭辞、サイトの URL、WordPress を置いたフォルダ(`ABSPATH`)など

> 写しから非公開の項目が外れるのは、WordPress のソースを読んで分かったことです。実際にコピーした中身は、自分では確かめていません(未確認)。人に渡す前に、中身に目を通してください。

### どうしても phpinfo を使うとき

**マニュアル外の補足**(一般に言われていることです)。

1. **ファイル名を推測されにくくする**:`info.php`・`phpinfo.php`・`test.php` のような名前は、攻撃する人が真っ先に探す。ランダムな名前にする
2. **出す情報をしぼる**:秘密が出る `INFO_ENVIRONMENT` と `INFO_VARIABLES` を外す
   ```php
   <?php phpinfo(INFO_GENERAL | INFO_CONFIGURATION | INFO_MODULES); ?>
   ```
   AI(Claude)が手元で試したところ、この書き方では、ダミーで入れた Cookie・Basic 認証のパスワード・環境変数は**どれも表示されませんでした**(自分では未確認)。ただし、PHP のバージョン・ファイルの置き場所・設定の値は出るので、ヒントになる情報は残る
3. **見られる人をしぼる**:置く場所に Basic 認証や IP アドレスの制限をかける(Basic 認証は、上のとおり `INFO_VARIABLES` があるとパスワードが見えてしまうので、2 と合わせて使う)
4. **確かめたら、すぐに消す**:置きっぱなしにしない。昔置いたものが残っていないか、ときどきサーバーのファイルを探す
5. **画面のスクリーンショットや写しを人に渡さない**(渡すなら、Cookie・パスワード・環境変数の部分を消してから)

### phpinfo を使えなくする(サーバーの設定を変えられるとき)

php.ini の `disable_functions` に `phpinfo` を書くと、phpinfo 関数を使えなくできます。PHP の公式マニュアルによると、この設定は次のとおりです。

- 指定した組み込みの関数を使えなくする。関数の名前をカンマで区切って並べる
- **php.ini で設定する必要がある**(Apache の httpd.conf では設定できない)
- 「この設定はすり抜けることができ、共用サーバーの環境で十分なセキュリティ対策と考えるべきではない」という注意がある

レンタルサーバーでは php.ini を自由に変えられないことがあります。使っているサーバー会社の説明を確かめてください。

## メモ

- この記事は、PHP の公式マニュアルの原稿(GitHub の `php/doc-en`)と、WordPress のソース(GitHub の `WordPress/wordpress-develop`)を読んで書いた。php.net と wordpress.org のページそのものは、書いたときに開けなかったので見ていない。マニュアルの文の訳は、自分でしたもの
- 「AI(Claude)が試した」と書いた部分は、AI が手元のテスト用の PHP 8.3(コマンドラインの組み込みサーバー)で、ダミーの値を使って試した結果。実際の WordPress のサーバーでは試していない
- phpinfo の画面の見た目や項目は、PHP のバージョンやサーバーの設定によって変わる
- WordPress の「サイトヘルス」の画面の名前(「ツール」「サイトヘルス」「情報」「サイト情報をクリップボードにコピー」)は、日本語の画面で自分では確かめていない(未確認)
