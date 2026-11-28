---
layout: post
part: 機械学習(1)
title: ベクトルと行列
categories: [ml_1, vector_matrix]
chapter: 1
section: 4
section_title: 速さを比べる
description: 1万件のデータで、素のRubyとNumoの計算時間を比べます。
---

## {{ page.section_title }}

### データを増やす

3人ではどちらで書いても一瞬なので、データを増やします。100個の数字でできたベクトルを1万件作り、質問のベクトルに一番似ているものを探します。

これは、LLM の検索（RAG）で「質問に一番近い文章を探す」ときと同じ計算です。実際の文章のベクトルは数百〜数千個の数字でできています。

### ファイルを作る

```bash
ml $ touch compare.rb
```

compare.rb

```ruby
require "numo/narray"

def dot(a, b)
  a.zip(b).map { |x, y| x * y }.inject(:+)
end

def norm(v)
  Math.sqrt(v.map { |x| x * x }.inject(:+))
end

def cosine(a, b)
  dot(a, b) / (norm(a) * norm(b))
end

# 1万件のデータと、質問のベクトルを作る
docs = Array.new(10_000) { Array.new(100) { rand } }
query = Array.new(100) { rand }

# 素のRuby
start = Time.now
ruby_scores = docs.map { |doc| cosine(doc, query) }
ruby_best = ruby_scores.each_with_index.max.last
ruby_time = Time.now - start

# Numo
docs_n = Numo::DFloat.cast(docs)
query_n = Numo::DFloat.cast(query)

start = Time.now
norms = Numo::NMath.sqrt((docs_n**2).sum(axis: 1))
numo_scores = docs_n.dot(query_n) / (norms * Math.sqrt((query_n**2).sum))
numo_best = numo_scores.max_index
numo_time = Time.now - start

puts "素のRuby: #{ruby_best}番目 #{ruby_time.round(4)}秒"
puts "Numo    : #{numo_best}番目 #{numo_time.round(4)}秒"
```

- `Numo::DFloat.cast` で、Ruby の配列を Numo の行列に変換しています。両方とも同じデータで計算します。
- `each_with_index.max.last` は、一番大きい値の位置を取り出しています。Numo の `max_index` と同じことをしています。

### ファイルの実行

bash
```
ml $ ruby compare.rb
```

### 結果

```
素のRuby: 4821番目 0.4731秒
Numo    : 4821番目 0.0041秒
```

（番号と秒数は、実行するたびに変わります）

同じ答えになり、Numo のほうが100倍ほど速い。

### なぜ速いのか

素の Ruby では、1万件 × 100個 の掛け算を Ruby のループで1つずつ処理しています。Numo は、行列の計算をまとめて C言語 で処理するので、Ruby のループがなくなるぶん速くなります。

計算の中身はどちらも「掛けて、足して、長さで割る」だけです。中身を理解するには素の Ruby、たくさんのデータを扱うには Numo、という使い分けになります。

#### *ここで試したいこと

- データを10万件に増やして、差がどう変わるか確認する。
- ベクトルの数字を100個から1000個に増やしてみる。
- 一番似ているものだけでなく、上位5件を表示する。（Numo では `sort_index` が使えます）
