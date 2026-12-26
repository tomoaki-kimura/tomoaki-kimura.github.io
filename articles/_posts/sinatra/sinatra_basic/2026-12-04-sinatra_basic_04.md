---
layout: post
part: sinatra
title: Sinatra基礎
categories: [sinatra, sinatra_basic]
chapter: 1
section: 4
section_title: CSSや画像を置く場所（public）
description: CSSや画像などのファイルをpublicフォルダに置いて、ページから読み込みます。
---

## {{ page.section_title }}

### そのまま返すファイルは public に置く

CSS や画像のように、Ruby で何も処理せず**そのままブラウザに渡すファイル**は、`public` フォルダに置きます。

| フォルダ | 置くもの |
|---|---|
| `views` | ERB ファイル。Ruby で処理してから HTML として返す |
| `public` | CSS・画像・JavaScript など。そのまま返す |

### フォルダとファイルを作る

```bash
hello_sinatra $ mkdir -p public/css public/images
hello_sinatra $ touch public/css/style.css
```

`public/images` には、好きな画像を1枚入れておきます（ここでは `logo.png` とします）。

フォルダ構成

```
hello_sinatra/
├── app.rb
├── public/
│   ├── css/
│   │   └── style.css
│   └── images/
│       └── logo.png
└── views/
    ├── layout.erb
    ├── index.erb
    └── about.erb
```

フォルダ名は必ず `public` にします。Sinatra は `public` フォルダがあれば、中のファイルを自動で返してくれます。app.rb に何か書き足す必要はありません。

### CSS を書く

public/css/style.css

```css
body {
  font-family: sans-serif;
  margin: 0 auto;
  max-width: 800px;
  padding: 20px;
}

nav {
  background-color: #333;
  padding: 10px;
}

nav a {
  color: white;
  text-decoration: none;
}

h1 {
  color: tomato;
}
```

### layout で CSS を読み込む

CSS はすべてのページで使うので、`layout.erb` の `<head>` に書きます。

views/layout.erb

```erb
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <title>Hello Sinatra</title>
  <link rel="stylesheet" href="/css/style.css">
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

**ここが一番間違えやすいところです。** ファイルは `public/css/style.css` にありますが、URL は `/css/style.css` です。`public` は URL に含めません。

| ファイルの場所 | URL |
|---|---|
| `public/css/style.css` | `/css/style.css` |
| `public/images/logo.png` | `/images/logo.png` |

`href="/public/css/style.css"` と書くと、ファイルが見つからず CSS が効きません。

また、先頭の `/` も忘れないようにしましょう。`href="css/style.css"` のように `/` を付けないと、`/hello/taro` のような階層のある URL のページでは `/hello/css/style.css` を探しに行ってしまい、CSS が読み込めません。

### 画像を表示する

views/about.erb

```erb
<h1>このサイトについて</h1>
<img src="/images/logo.png" alt="ロゴ" width="200">
<p>Sinatraの練習用サイトです。</p>
```

画像も同じく、URL に `public` は含めません。

### ファイルの実行

```bash
hello_sinatra $ ruby app.rb
```

ブラウザで `http://localhost:4567` を開きます。

public のファイルは、アクセスのたびにそのまま読み込んで返しています。CSS や画像を書き換えたときも、保存してブラウザを再読み込みするだけで反映されます。

### 結果

- ナビゲーションの背景が黒になり、見出しの色が変わる
- 「このサイトについて」のページに画像が表示される

<img src="/assets/images/posts/sinatra/sinatra_basic_0005.jpg" alt="CSSが効いたトップページの画像" class="w-full md:w-md">

<img src="/assets/images/posts/sinatra/sinatra_basic_0006.jpg" alt="ロゴ画像が表示されたこのサイトについてページの画像" class="w-full md:w-md">

うまく表示されないときは、ブラウザで `http://localhost:4567/css/style.css` を直接開いてみましょう。CSS の中身が表示されればファイルの場所は合っています。「Sinatra doesn’t know this ditty.」と出る場合は、ファイルの場所か名前が間違っています。

#### *ここで試したいこと

- `public/css/style.css` の色を変えて、再読み込みだけで変わることを確認してみよう。
- `href` をわざと `/public/css/style.css` にして、CSS が効かなくなることを確認してみよう。
