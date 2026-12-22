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

### ページを増やす

app.rb

```ruby
require "sinatra"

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

サーバーを再起動して、以下の URL をそれぞれ開いてみます。

- `http://localhost:4567/`
- `http://localhost:4567/about`
- `http://localhost:4567/contact`

URL ごとに違う文字が表示されれば成功です。

存在しない URL（例：`http://localhost:4567/hoge`）を開くと、Sinatra が「Sinatra doesn’t know this ditty.」というエラーページを表示します。これは「そのルーティングは書かれていない」という意味です。

### URL の一部を受け取る（パスパラメータ）

URL の中に `:名前` と書くと、その部分を値として受け取れます。

app.rb に追加

```ruby
get "/hello/:name" do
  "こんにちは、#{params[:name]}さん"
end
```

`http://localhost:4567/hello/taro` を開くと `こんにちは、taroさん` と表示されます。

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
