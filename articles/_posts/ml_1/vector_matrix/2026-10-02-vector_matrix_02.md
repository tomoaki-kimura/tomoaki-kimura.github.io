---
layout: post
part: 機械学習(1)
title: ベクトルと行列
categories: [ml_1, vector_matrix]
chapter: 1
section: 2
section_title: コサイン類似度で「似ている」を測る
description: ベクトルの長さで割ることで、好みの「向き」が近いかどうかを比べます。
---

## {{ page.section_title }}

### 内積だけだと困ること

前のセクションでは、自分との内積が一番大きかったのは Bさん でした。

| | アクション | パズル | RPG | 内積 |
| --- | --- | --- | --- | --- |
| 自分 | 5 | 1 | 0 | |
| Aさん | 4 | 1 | 1 | 21 |
| Bさん | 5 | 5 | 5 | 30 |

でも、好みが似ているのは「アクションが好きでパズルとRPGはあまり」の Aさん のはずです。Bさん は何でも5をつける人なので、数字が全体的に大きいぶん、内積も大きくなってしまいます。

### ベクトルの長さ（ノルム）

そこで、ベクトルの **長さ** を考えます。長さは「それぞれを2乗して足し、ルートをとったもの」です。

```
[5, 5, 5] の長さ = √(5×5 + 5×5 + 5×5) = √75 ≒ 8.66
```

数字が全体的に大きいベクトルほど、長さも大きくなります。

### コサイン類似度

内積を、2つのベクトルの長さで割ったものを **コサイン類似度** と呼びます。

```
コサイン類似度 = 内積 ÷ (aの長さ × bの長さ)
```

数字の大きさの影響が消えて、「好みの **向き** がどれくらい近いか」だけが残ります。1に近いほど似ていて、0に近いほど似ていません。

vector.rb

```ruby
def dot(a, b)
  a.zip(b).map { |x, y| x * y }.inject(:+)
end

def norm(v)
  Math.sqrt(v.map { |x| x * x }.inject(:+))
end

def cosine(a, b)
  dot(a, b) / (norm(a) * norm(b))
end

me = [5, 1, 0]
a  = [4, 1, 1]
b  = [5, 5, 5]
c  = [0, 2, 5]

p cosine(me, a).round(3)
p cosine(me, b).round(3)
p cosine(me, c).round(3)
```

### ファイルの実行

bash
```
ml $ ruby vector.rb
```

### 結果

```
0.971
0.679
0.073
```

Aさん が一番似ている、という感覚どおりの結果になる。

### 一番似ている人を探す

名前とベクトルをハッシュにまとめて、`max_by` で一番似ている人を探します。`max_by` は `["Aさん", [4, 1, 1]]` のような名前とベクトルのペアを返すので、`first` で名前を取り出します。

vector.rb

```ruby
(略)
me = [5, 1, 0]

people = {
  "Aさん" => [4, 1, 1],
  "Bさん" => [5, 5, 5],
  "Cさん" => [0, 2, 5]
}

best = people.max_by { |name, vector| cosine(me, vector) }
puts "一番似ているのは#{best.first}です"
```

### ファイルの実行

bash
```
ml $ ruby vector.rb
```

### 結果

```
一番似ているのはAさんです
```

### ここまでのコード

vector.rb

```ruby
def dot(a, b)
  a.zip(b).map { |x, y| x * y }.inject(:+)
end

def norm(v)
  Math.sqrt(v.map { |x| x * x }.inject(:+))
end

def cosine(a, b)
  dot(a, b) / (norm(a) * norm(b))
end

me = [5, 1, 0]

people = {
  "Aさん" => [4, 1, 1],
  "Bさん" => [5, 5, 5],
  "Cさん" => [0, 2, 5]
}

best = people.max_by { |name, vector| cosine(me, vector) }
puts "一番似ているのは#{best.first}です"
```

#### *ここで試したいこと

- `[5, 1, 0]` と `[10, 2, 0]` のコサイン類似度を計算して、どうなるか確認する。
- ジャンルを1つ増やして、4つの数字で同じことをやってみる。
- 似ている順に全員を並べて表示する。（`sort_by` を使う）
