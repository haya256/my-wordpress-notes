---
title: WordPress サイトを静的な HTML サイトにする(検索つき)
nav_order: 1
summary: WordPress を HTML・CSS・JavaScript だけのサイトに書き出し、Pagefind で検索を付ける方法
keywords: [静的化, Python, pip, npx, Node.js 不要, 静的サイト, static, HTML 書き出し, エクスポート, Simply Static, Staatic, WP2Static, wget, 検索, サイト内検索, Pagefind, 全文検索, インデックス, Algolia, Fuse.js]
checked: 2026-12-18
verified: 未確認
thirdparty: [Simply Static, Staatic, WP2Static, Pagefind, Algolia]
source:
  - https://wordpress.org/plugins/simply-static/
  - https://simplystatic.com/pricing/
  - https://docs.simplystatic.com/article/95-set-up-fuse-js
  - https://wordpress.org/plugins/staatic/
  - https://github.com/elementor/wp2static
  - https://pagefind.app/
  - https://pagefind.app/docs/
  - https://pagefind.app/docs/indexing/
  - https://pagefind.app/docs/installation/
  - https://pagefind.app/docs/multilingual/
---

# WordPress サイトを静的な HTML サイトにする(検索つき)

> この記事で紹介する Simply Static・Staatic・WP2Static・Pagefind・Algolia は、WordPressの公式機能ではありません。それぞれ別の開発元が作っている外部のプラグイン・ツール・サービスです。紹介するだけで、推奨や保証はしません。使う前に、各提供元のライセンスや規約を確認してください。

## 要点

- WordPress で作ったサイトは、**静的化プラグイン**(Simply Static など)で HTML・CSS・JavaScript・画像のファイルに書き出せる。書き出したファイルは、PHP やデータベースのないサーバー(GitHub Pages など)にそのまま置ける
- 書き出すと、WordPress の検索(`?s=キーワード`)は動かなくなる。かわりに **Pagefind** を使うと、静的なファイルだけでサイト内検索を付けられる
- Pagefind は、検索用のデータ(インデックス)を**小さなかたまりに分けて**作る。ブラウザは、検索した言葉に関係するかたまりだけを読みこむので、**記事が多いサイトでも、全文を1つのファイルで配らずにすむ**(公式の説明では、1万ページのサイトでも通信量は合計 300kB 以下)

## 検索は難しい?——結論:Pagefind ならできる

静的なサイトの検索でよくあるのは、「全記事の本文を1つの JSON ファイルにまとめてブラウザに読ませ、JavaScript で探す」方法(lunr.js・Fuse.js など)です。この方法は、記事が多いと JSON が大きくなり、検索のたびに重いファイルを読むことになります。今回の条件(データ量が多い・全文を持たせない)には合いません。

条件に合う方法を比べると、次のとおりです。

| 方法 | ブラウザが読むもの | 本文で探せるか | サーバー | 向いている場合 |
|---|---|---|---|---|
| **Pagefind**(おすすめ) | 検索語に関係する、インデックスの小さなかたまりだけ | できる | いらない | 記事が多い。静的なまま検索したい |
| タイトル・抜粋だけの JSON を自作 | 全記事のタイトル・抜粋(本文は入れない) | できない(タイトルと抜粋だけ) | いらない | 記事数がそこそこで、タイトルで探せれば十分 |
| 外部の検索サービス(Algolia など) | 検索結果だけ(探すのはサービス側) | できる | サービスの契約が必要 | 大規模で、費用をかけてもよい |
| 本文を全部入れた JSON(lunr.js・Fuse.js など) | 全記事の本文 | できる | いらない | 記事が少ない(**今回は使わない**) |

> Pagefind のインデックスも、元にしているのは全記事の本文です。ただし、サーバーに置くのは細かく分けたファイルで、**利用者のブラウザが毎回すべてを読むわけではありません**。「全文を1つのファイルにしてブラウザに持たせる」方法とは、ここが違います。

Simply Static の有料版(Pro)にも検索機能(Fuse.js か Algolia を選ぶ)があります。公式のドキュメントには「書き出すときにインデックスを作り、訪問者はブラウザでそのインデックスを検索する」とあります。インデックスに何がどれだけ入るか、分けて読みこむかは確かめていません(未確認)。

## 全体の流れ

1. 書き出す前の準備(静的にすると動かなくなるものを確かめる)
2. 静的化プラグインで、サイトをファイルに書き出す
3. 書き出したフォルダに Pagefind をかけて、検索用のインデックスを作る
4. 手元で動かして確かめる
5. サーバーに置く

**記事を直したら、2〜5 をやり直します。** WordPress は「原稿を書く場所」として手元や非公開の場所に残しておき、公開するのは書き出したファイルだけ、という使い方になります。

## 手順

### 1. 書き出す前の準備

静的なファイルには PHP もデータベースもないので、**サーバー側で処理する機能は動かなくなります**。Simply Static と Staatic の説明では、次のようなものが挙げられています。

- お問い合わせフォーム(WordPress に送り返すもの)
- コメント
- WordPress の検索(`?s=`)
- ネットショップ(WooCommerce など)、会員制のページ、ログインが必要なページ
- 開く人ごとに中身が変わるもの、サーバーと頻繁にやりとりする機能

これらを使っているなら、なくすか、外部のサービスに置きかえるかを先に決めます。テーマやウィジェットの**検索フォーム**も、そのままだと `?s=` に飛んで何も出ないので、手順3の Pagefind の検索窓に置きかえます。

ほかに、次も決めておきます。

- 公開する URL(ドメインの直下か、`https://example.com/blog/` のようなサブフォルダか)。リンクの書き方に関わります
- パーマリンク(「設定」→「パーマリンク」)。`?p=123` のような形より、「投稿名」などのフォルダ形式のほうが静的なファイルにしやすい(一般的な話。未確認)

### 2. サイトをファイルに書き出す

主な方法は次のとおりです(2026-12-18 時点の情報)。

| 方法 | 無料版でできること | メモ |
|---|---|---|
| **Simply Static**(プラグイン) | ZIP でダウンロード、またはサーバー内のフォルダに書き出し | 有効インストール数 4万以上。GitHub・Netlify・S3 などへの直接の配置、フォーム、コメント、検索は有料版(Pro) |
| **Staatic**(プラグイン) | フォルダ・ZIP のほか、Amazon S3・GitHub・Netlify・SFTP にも配置できる | 有効インストール数 3,000 以上。フォーム・検索の連携は有料版 |
| **WP2Static**(プラグイン) | — | wordpress.org のプラグイン一覧ではなく、GitHub などで配布。今の更新状況は未確認 |
| `wget` で丸ごと取得 | プラグインなしで、公開中のサイトを巡回して保存する | リンクの書きかえ漏れや、JavaScript で読みこむファイルの取りこぼしが出やすい |

ここでは Simply Static の無料版を例にします。

1. 「プラグイン」→「新規プラグインを追加」で **Simply Static** を探して、インストール・有効化する
2. 「Simply Static」→「Settings」で、書き出し方(ZIP か、サーバー内のフォルダか)と、URL の形(絶対 URL か、相対パスか)を選ぶ。公開する URL に合わせる
3. 「Generate」(書き出し)を実行する
4. できた ZIP をダウンロードして展開する。この記事では、展開したフォルダを `site/` とする

> Simply Static のレビューには、「相対パスがずれて CSS や画像が読みこまれない」という声もあります。書き出したら、手順4で必ず見た目を確かめます。

`wget` を使う場合の一般的な例(AI が書いたもの。試していない):

```bash
wget --mirror --convert-links --adjust-extension --page-requisites --no-parent https://example.com/
```

### 3. Pagefind で検索を付ける

#### 3-1. 本文の場所に印を付ける(テーマ側。書き出す前に)

何もしなければ、Pagefind は各ページの `<body>` の中を全部インデックスにします(`nav`・`footer`・`script`・`form` は自動で除かれる)。サイドバーや「関連記事」まで入ると検索結果が散らかるので、**記事の本文の部分にだけ** `data-pagefind-body` を付けます。

```html
<main data-pagefind-body>
  ……記事の本文……
</main>
```

- `data-pagefind-body` が**サイトのどこか1ページにでもあると、付いていないページはインデックスに入らなくなります**。一覧ページやタグのページを検索結果に出したくないときは、むしろ便利です。出したいページがあれば、そのテンプレートにも付けます
- 本文の中で除きたい部分(広告・シェアボタンなど)には `data-pagefind-ignore` を付けます
- テーマに手を入れるときは、テーマを直接書きかえず、子テーマや、ブロックテーマならサイトエディターのテンプレートで付けます(付け方はテーマによってちがう。未確認)

#### 3-2. 検索窓を置く(テーマ側。書き出す前に)

検索窓を出したい場所(ヘッダーなど)に、次の HTML を入れます。ブロックエディターなら「カスタム HTML」ブロックで入れられます。

```html
<link href="/pagefind/pagefind-component-ui.css" rel="stylesheet">
<script src="/pagefind/pagefind-component-ui.js" type="module"></script>

<pagefind-modal-trigger></pagefind-modal-trigger>
<pagefind-modal></pagefind-modal>
```

- これは Pagefind 1.5.0 からの「Component UI」の書き方です。前の書き方(`pagefind-ui.js` と `PagefindUI`)は、Component UI に置きかえられたと公式サイトに書かれています
- `/pagefind/...` のファイルは、次の 3-3 で Pagefind が作ります。WordPress の画面で見ているうちは、まだないので検索窓は動きません
- サイトをサブフォルダ(例:`/blog/`)に置くときは、パスを `/blog/pagefind/...` にします
- テーマの検索フォーム(`?s=` に飛ぶもの)は外しておきます

#### 3-3. インデックスを作る(書き出したあとに、毎回)

Pagefind の本体は Rust で作られた実行ファイルです。Python(pip)・Node.js(npm)・単体の実行ファイルのどれで入れても、同じ本体が動いて同じインデックスができます。**Node.js は要りません。** ここでは Python で入れます。

最初の1回だけ、Pagefind を入れます。

```bash
python3 -m pip install 'pagefind[extended]'
```

書き出したフォルダ `site/` を指定して実行します(記事を更新するたびに行う)。

```bash
python3 -m pagefind --site site
```

- `site/pagefind/` に、検索の JavaScript・CSS とインデックスのかたまりができます
- 最近の Linux(Ubuntu など)では、システムの Python に `pip install` すると「externally-managed-environment」というエラーで断られることがあります(一般的な話)。そのときは、仮想環境(venv)を作ってその中に入れます
  ```bash
  python3 -m venv .venv
  .venv/bin/pip install 'pagefind[extended]'
  .venv/bin/python -m pagefind --site site
  ```
- **日本語について**:Pagefind は `<html lang="ja">` を見て、言語ごとにインデックスを作ります。日本語のように単語の間に空白がない言語の区切り(分かち書き)は、「extended」版だけが対応しています。Python では `pagefind[extended]` を入れます(`pagefind[bin]` は小さい標準版で、日本語の区切りに対応していない)。WordPress の「設定」→「一般」の「サイトの言語」が日本語なら、多くのテーマは `<html lang="ja">` を出します(テーマ次第。未確認)

ほかの入れ方:

| 入れ方 | インデックスを作るコマンド | メモ |
|---|---|---|
| 実行ファイルを直接ダウンロード | `./pagefind_extended --site site` | https://github.com/pagefind/pagefind/releases から、OS に合った `pagefind_extended` を取ってくる。Python も Node.js も要らない |
| Node.js がある人向け(npx) | `npx -y pagefind --site site` | `npx` は Pagefind を毎回その場で取ってきて実行する。extended 版がふつう。インデックスを作るたびに Node.js を使う |

> どの入れ方でも、Python や Node.js を使うのは**手元の PC でインデックスを作るときだけ**です。公開するサーバーにも、見る人のブラウザにも要りません。

### 4. 手元で確かめる

`site/` を手元のウェブサーバーで開きます。Python の簡易サーバーで足ります(Pagefind はサーバー側で何も処理しないため)。

```bash
python3 -m http.server 8000 -d site
```

ブラウザで http://localhost:8000/ を開きます。

- **`site/` を一番上(ドキュメントルート)にして開く**。検索窓の HTML は `/pagefind/...` とサイトの一番上からのパスで書いているので、`site/` の一つ上で開くと検索が動かない(`cd site` してから `python3 -m http.server 8000` でも同じ)
- うまく動かないときは、`.wasm` ファイル(検索の中身)の種類をサーバーが正しく伝えているかを疑う。古い Python だと伝えない可能性がある(どのバージョンからかは未確認)。そのときは、Pagefind の `--serve`(インデックスを作ってから、そのまま手元のサーバーで開く。ポート 1414)を使う:`python3 -m pagefind --site site --serve`

開いたら、次を確かめます。

- CSS・画像・リンクがくずれていないか
- 検索窓に日本語の言葉を入れて、記事が見つかるか
- サイドバーなど、本文以外の言葉で記事が引っかからないか

> HTML ファイルをダブルクリックして開く(`file://`)と、検索が動かない可能性があります(公式の説明には書かれていない。未確認)。確かめるときは、上のようにウェブサーバー経由で開きます。

### 5. サーバーに置く

`site/` の中身(`pagefind/` フォルダも含めて)を、静的なファイルを置けるサーバーにアップロードします。GitHub Pages・Netlify・Cloudflare Pages・Amazon S3 など、PHP の動かないところでかまいません。

## 記事を更新するとき

1. WordPress で記事を書く・直す
2. もう一度書き出す(手順2)
3. もう一度 `python3 -m pagefind --site site` を実行する(手順3-3)。**忘れると、新しい記事が検索に出ない**
4. 確かめて、アップロードする

毎回の手作業が面倒なら、2〜4 をまとめたシェルスクリプトを作っておくと楽です。Staatic(無料版)や Simply Static(有料版)の、GitHub などへ直接配置する機能を使う場合は、Pagefind をいつ実行するか(GitHub Actions でビルドするなど)を別に考える必要があります(未確認)。

## メモ

- この記事は、AI(Claude)が各プラグイン・ツールの公式ページを読んでまとめたもの。**haya256 も AI も、まだ実際には試していない**(2026-12-18 時点)
- Pagefind の「1万ページでも通信量 300kB 以下(多くのサイトでは 100kB 前後)」は公式サイトの説明。自分のサイトでどうなるかは未確認
- タイトル・抜粋だけで探せれば十分なら、WordPress の REST API(`/wp-json/wp/v2/posts`)などから、タイトル・URL・抜粋だけの JSON を作り、小さなスクリプトで探す方法もある。記事が非常に多いと、この JSON も大きくなる(未確認)
- Simply Static・Staatic の有料版、Algolia は費用がかかる。値段や条件は変わるので、使うときに公式サイトで確かめる
