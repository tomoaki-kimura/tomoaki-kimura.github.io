---
layout: post
part: sinatra
title: Sinatra基礎
categories: [sinatra, sinatra_basic]
chapter: 1
section: 3
section_title: ビュー（ERB）でHTMLを返す
description: viewsフォルダにERBファイルを置き、HTMLのページを返します。共通部分はlayoutにまとめます。
---

## {{ page.section_title }}

### 文字列の代わりに HTML ファイルを返す

ここまではブロックの中で文字列を返していましたが、実際の Web ページは HTML で書きます。
Sinatra では `views` フォルダに置いた **ERB** ファイルを HTML として返せます。

ERB は「HTML の中に Ruby を埋め込める」ファイルです。

### views フォルダを作る

```bash
hello_sinatra $ mkdir views
hello_sinatra $ touch views/index.erb
```

フォルダ構成

```
hello_sinatra/
├── app.rb
└── views/
    └── index.erb
```

フォルダ名は必ず `views` にします。Sinatra は `views` フォルダの中からファイルを探します。

### ERB ファイルを返す

views/index.erb

```erb
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <title>Hello Sinatra</title>
</head>
<body>
  <h1>トップページ</h1>
  <p>Sinatraで作ったページです。</p>
</body>
</html>
```

app.rb

```ruby
require "sinatra"
require "sinatra/reloader"

get "/" do
  erb :index
end
```

`erb :index` は「`views/index.erb` を HTML にして返す」という意味です。拡張子 `.erb` は書きません。

`http://localhost:4567` を開くと、HTML のページが表示されます。

ERB ファイルは、アクセスのたびに Sinatra が読み直しています。そのため reloader がなくても、ERB を書き換えたときは保存してブラウザを再読み込みするだけで反映されます。

### Ruby の値を HTML に埋め込む

ルーティングのブロックの中で `@` から始まる変数（インスタンス変数）に値を入れると、ERB の中で使えます。

app.rb

```ruby
get "/" do
  @title = "トップページ"
  @fruits = ["りんご", "みかん", "ぶどう"]
  erb :index
end
```

views/index.erb の `<body>` の中

```erb
<body>
  <h1><%= @title %></h1>
  <ul>
    <% @fruits.each do |fruit| %>
      <li><%= fruit %></li>
    <% end %>
  </ul>
</body>
```

ERB には2種類のタグがあります。

| タグ | 意味 |
|---|---|
| `<%= 〜 %>` | Ruby を実行して、**結果を HTML に書き出す** |
| `<% 〜 %>` | Ruby を実行するだけで、**何も書き出さない**（`each` や `if` に使う） |

### 共通部分を layout にまとめる

ページが増えると、`<head>` などの共通部分を毎回書くのは大変です。
`views/layout.erb` というファイルを作ると、すべてのページがこのレイアウトの中に入って表示されます。

```bash
hello_sinatra $ touch views/layout.erb views/about.erb
```

views/layout.erb

```erb
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <title>Hello Sinatra</title>
</head>
<body>
  <nav>
    <a href="/">トップ</a> |
    <a href="/about">このサイトについて</a>
  </nav>
  <%= yield %>
</body>
</html>
```

`<%= yield %>` の部分に、各ページの ERB の中身が入ります。

views/index.erb（共通部分を消して、中身だけにする）

```erb
<h1><%= @title %></h1>
<ul>
  <% @fruits.each do |fruit| %>
    <li><%= fruit %></li>
  <% end %>
</ul>
```

views/about.erb

```erb
<h1>このサイトについて</h1>
<p>Sinatraの練習用サイトです。</p>
```

app.rb

```ruby
require "sinatra"
require "sinatra/reloader"

get "/" do
  @title = "トップページ"
  @fruits = ["りんご", "みかん", "ぶどう"]
  erb :index
end

get "/about" do
  erb :about
end
```

### 結果

フォルダ構成

```
hello_sinatra/
├── app.rb
└── views/
    ├── layout.erb
    ├── index.erb
    └── about.erb
```

どちらのページにもナビゲーションが表示され、リンクでページを行き来できる。

<img src="/assets/images/posts/sinatra/sinatra_basic_0004.jpg" alt="ナビゲーションと果物のリストが表示されたトップページの画像" class="w-full md:w-md">

#### *ここで試したいこと

- `/contact` のページを追加して、ナビゲーションにもリンクを足してみよう。
- `@fruits` に要素を追加して、リストが増えることを確認してみよう。
