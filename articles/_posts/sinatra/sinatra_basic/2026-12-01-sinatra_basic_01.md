---
layout: post
part: sinatra
title: Sinatra基礎
categories: [sinatra, sinatra_basic]
chapter: 1
section: 1
section_title: Hello Sinatra
description: Sinatraをインストールし、ファイル1つだけでWebアプリを動かします。
---

## {{ page.section_title }}

### Sinatraとは

Sinatra は Ruby で Web アプリを作るためのライブラリ（gem）です。「この URL にアクセスされたら、これを返す」という書き方だけで Web アプリが作れます。

まずは一番シンプルな形、**ファイル1つ**で動かしてみましょう。

### ディレクトリとファイルを作る

```bash
$ mkdir hello_sinatra
$ cd hello_sinatra
hello_sinatra $ touch app.rb
```

### gem をインストールする

```bash
hello_sinatra $ gem install sinatra rackup puma
```

`sinatra` だけでなく `rackup` と `puma` も入れています。この2つが何をするのかは、次で説明します。

### Rack・rackup・Puma とは

Web アプリが動くには、**ブラウザとやりとりする係（Webサーバー）**と、**返す内容を作る係（アプリ）**の2つが必要です。

```
ブラウザ  ⇄  Webサーバー（Puma）  ⇄  Rack  ⇄  アプリ（Sinatra）
```

| 名前 | 役割 |
|---|---|
| Puma | Webサーバー。ブラウザからのアクセスを受け取り、結果をブラウザに送り返す |
| Sinatra | アプリを作るためのライブラリ。「この URL ならこれを返す」を書く |
| Rack | Webサーバーとアプリの間の**決まりごと**。「アクセスの情報はこの形で渡す」「返事はこの形で返す」を決めている |
| rackup | Rack の決まりごとに沿って、Webサーバーを起動する道具 |

Rack という共通の決まりごとがあるおかげで、Sinatra は Puma 以外のサーバーでも動きますし、Puma も Sinatra 以外（Rails など）を動かせます。Rails も Sinatra と同じく、Rack の上で動いているアプリです。

#### 昔は sinatra だけで動いた

古い記事では `gem install sinatra` だけで動かしているものがあります。

- 以前は Ruby に **WEBrick** という Web サーバーが最初から入っていたので、サーバーを別に入れなくても動いた
- Ruby 3.0 で WEBrick が Ruby から外れたので、サーバーを自分で入れる必要がある
- Sinatra 4 からは、サーバーを起動する部分が `rackup` という別の gem に分かれた

古い手順のまま `sinatra` だけ入れると、起動時にエラーになるので注意しましょう。

インストールできたか確認します。

```bash
hello_sinatra $ gem list sinatra

*** LOCAL GEMS ***

sinatra (4.x.x)
```

### アプリ本体

app.rb

```ruby
require "sinatra"

get "/" do
  "Hello Sinatra!"
end
```

これだけです。

- `require "sinatra"` で Sinatra を読み込む
- `get "/" do 〜 end` は「`/`（トップページ）に GET でアクセスされたら、ブロックの中を実行する」という意味
- ブロックの最後の値（ここでは文字列 `"Hello Sinatra!"`）がそのままブラウザに返される

### ファイルの実行

```bash
hello_sinatra $ ruby app.rb
== Sinatra (v4.x.x) has taken the stage on 4567 for development with backup from Puma
...
* Listening on http://127.0.0.1:4567
```

ターミナルが止まったように見えますが、これはサーバーがアクセスを待っている状態です。

ブラウザで `http://localhost:4567` を開きます。

### 結果

ブラウザに `Hello Sinatra!` と表示される。

<img src="/assets/images/posts/sinatra/sinatra_basic_0001.jpg" alt="ブラウザにHello Sinatra!と表示された画像" class="w-full md:w-md">

### サーバーを止める

ターミナルで `Ctrl + C` を押すとサーバーが止まります。

### コードを変えたら再起動する

app.rb を書き換えても、動いているサーバーには反映されません。

1. `Ctrl + C` でサーバーを止める
2. `ruby app.rb` でもう一度起動する
3. ブラウザを再読み込みする

この流れを覚えておきましょう。毎回再起動しなくて済む方法は、次のページで紹介します。

#### *ここで試したいこと

- `"Hello Sinatra!"` を自分の名前に変えて、再起動してから表示を確認してみよう。
- サーバーを止めた状態でブラウザを再読み込みすると、どうなるか確認してみよう。
