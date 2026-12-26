---
layout: post
part: sinatra
title: Sinatra基礎
categories: [sinatra, sinatra_basic]
chapter: 1
section: 2
section_title: ルーティング
description: URLごとに返す内容を変える「ルーティング」と、URLから値を受け取る方法を学びます。
---

## {{ page.section_title }}

### ルーティングとは

「どの URL にアクセスされたら、何を返すか」を決めることを**ルーティング**と言います。
前のページの `get "/" do 〜 end` も1つのルーティングです。

### 自動で読み込み直す（reloader）

前のページでは、app.rb を書き換えるたびに `Ctrl + C` → `ruby app.rb` で再起動していました。このページからは何度も app.rb を書き換えるので、**保存するだけで反映される**ようにしておきます。

`sinatra-contrib` という gem をインストールします。Sinatra に便利な機能を追加する gem です。

```bash
hello_sinatra $ gem install sinatra-contrib
```

app.rb の先頭に1行足します。

```ruby
require "sinatra"
require "sinatra/reloader"
```

`require "sinatra/reloader"` を書くと、アクセスがあるたびに app.rb が変わっていないか確認し、変わっていれば読み込み直してくれます。

この1行を足した後に**一度だけ**再起動すれば、それ以降は app.rb を保存してブラウザを再読み込みするだけで変更が反映されます。

### ページを増やす

app.rb

```ruby
require "sinatra"
require "sinatra/reloader"

get "/" do
  "トップページです"
end

get "/about" do
  "このサイトについて"
end

get "/contact" do
  "お問い合わせ"
end
```

保存したら、以下の URL をそれぞれ開いてみます。

- `http://localhost:4567/`
- `http://localhost:4567/about`
- `http://localhost:4567/contact`

URL ごとに違う文字が表示されれば成功です。

存在しない URL（例：`http://localhost:4567/hoge`）を開くと、Sinatra が「Sinatra doesn’t know this ditty.」というエラーページを表示します。これは「そのルーティングは書かれていない」という意味です。

<img src="/assets/images/posts/sinatra/sinatra_basic_0002.jpg" alt="Sinatra doesn’t know this dittyのエラーページの画像" class="w-full md:w-md">

ページの下の「Try this:」には、このURLを表示するために app.rb に書けばよいコードの例が出ています。

### URL の一部を受け取る（パスパラメータ）

URL の中に `:名前` と書くと、その部分を値として受け取れます。

app.rb に追加

```ruby
get "/hello/:name" do
  "こんにちは、#{params[:name]}さん"
end
```

`http://localhost:4567/hello/taro` を開くと `こんにちは、taroさん` と表示されます。

<img src="/assets/images/posts/sinatra/sinatra_basic_0003.jpg" alt="こんにちは、taroさんと表示された画像" class="w-full md:w-md">

受け取った値は `params` というハッシュに入っています。`:name` と書いた部分は `params[:name]` で取り出せます。

### ? の後ろの値を受け取る（クエリパラメータ）

`http://localhost:4567/search?word=ruby` のように、URL の `?` の後ろに `キー=値` を付けて値を渡すこともできます。こちらも `params` で受け取ります。

app.rb に追加

```ruby
get "/search" do
  "「#{params[:word]}」を検索しました"
end
```

`http://localhost:4567/search?word=ruby` を開くと `「ruby」を検索しました` と表示されます。

### 結果

app.rb 全体

```ruby
require "sinatra"
require "sinatra/reloader"

get "/" do
  "トップページです"
end

get "/about" do
  "このサイトについて"
end

get "/contact" do
  "お問い合わせ"
end

get "/hello/:name" do
  "こんにちは、#{params[:name]}さん"
end

get "/search" do
  "「#{params[:word]}」を検索しました"
end
```

#### *ここで試したいこと

- `get "/add/:a/:b"` を作って、`/add/3/5` を開いたら `8` と表示されるようにしてみよう。（ヒント：`params[:a]` は文字列なので `to_i` が必要）
- `/search` に `?word=` を付けずにアクセスすると、どう表示されるか確認してみよう。
