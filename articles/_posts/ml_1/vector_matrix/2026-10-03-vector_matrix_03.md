---
layout: post
part: 機械学習(1)
title: ベクトルと行列
categories: [ml_1, vector_matrix]
chapter: 1
section: 3
section_title: Numoで書き直す
description: 行列計算ライブラリNumoを使い、全員とのコサイン類似度を1回の計算で求めます。
---

## {{ page.section_title }}

### Numo とは

**Numo::NArray** は、Ruby で数値の配列（ベクトルや行列）をまとめて高速に計算するためのライブラリです。Python の NumPy に近い使い方ができます。機械学習ライブラリ **Rumale** も、内部で Numo を使っています。

### インストール

```bash
ml $ gem install numo-narray-alt
```

Numo には `numo-narray` と `numo-narray-alt` の2つの gem があります。`numo-narray-alt` は、更新が止まっていた `numo-narray` を引き継いでメンテナンスされている版で、次のチャプターで使う Rumale もこちらを使います。使い方（`require "numo/narray"` など）はまったく同じです。

2つを両方インストールすると読み込むときにぶつかるので、すでに `numo-narray` を入れている場合は削除しておきます。

```bash
ml $ gem uninstall numo-narray
```

### ファイルを作る

```bash
ml $ touch numo.rb
```

### ベクトルの計算

numo.rb

```ruby
require "numo/narray"

me = Numo::DFloat[5, 1, 0]
a  = Numo::DFloat[4, 1, 1]

p me * a
p (me * a).sum
p me.dot(a)
p Math.sqrt((me**2).sum)
```

`Numo::DFloat` は小数のベクトルを作るクラスです。

### ファイルの実行

bash
```
ml $ ruby numo.rb
```

### 結果

```
Numo::DFloat#shape=[3]
[20, 1, 0]
21.0
21.0
5.0990195135927845
```

- `me * a` は、同じ位置どうしの掛け算をまとめて行う。`zip` と `map` がいらない。
- `.sum` で全部足せる。`inject(:+)` の代わり。
- 内積は `dot` 1つで求められる。
- `me**2` で全部の数字を2乗できるので、長さも1行で書ける。

### 全員をまとめて「行列」にする

前のセクションでは、1人ずつ `cosine` を呼んでいました。Numo では、全員のベクトルを縦に積んだ **行列** を作ると、全員との内積を1回で計算できます。

```
         アクション パズル RPG
Aさん  [    4,      1,    1 ]
Bさん  [    5,      5,    5 ]
Cさん  [    0,      2,    5 ]
```

numo.rb

```ruby
require "numo/narray"

me = Numo::DFloat[5, 1, 0]

names = ["Aさん", "Bさん", "Cさん"]
people = Numo::DFloat[
  [4, 1, 1],
  [5, 5, 5],
  [0, 2, 5]
]

p people.dot(me)
```

### ファイルの実行

bash
```
ml $ ruby numo.rb
```

### 結果

```
Numo::DFloat#shape=[3]
[21, 30, 2]
```

行列とベクトルの `dot` で、1行ずつの内積がまとめて求められる。前のセクションと同じ数字になっていることを確認しよう。

### コサイン類似度をまとめて計算する

numo.rb

```ruby
(略)
dots = people.dot(me)
norms = Numo::NMath.sqrt((people**2).sum(axis: 1))
scores = dots / (norms * Math.sqrt((me**2).sum))

p scores
puts "一番似ているのは#{names[scores.max_index]}です"
```

- `sum(axis: 1)` は「行ごとに（横方向に）足す」という意味です。これで全員の長さが一度に求められます。
- `Numo::NMath.sqrt` は、ベクトルの全部の数字のルートをとります。
- `max_index` は一番大きい値の位置（番号）を返します。

### ファイルの実行

bash
```
ml $ ruby numo.rb
```

### 結果

```
Numo::DFloat#shape=[3]
[0.970725, 0.679366, 0.0728357]
一番似ているのはAさんです
```

ループを1つも書かずに、前のセクションと同じ結果になる。

#### *ここで試したいこと

- `people` に人を追加して、結果が変わるか確認する。
- `sum(axis: 0)` にすると何が求められるか確認する。
