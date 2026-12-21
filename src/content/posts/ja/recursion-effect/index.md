---
title: "再帰もエフェクト"
description: "開いた再帰から，MTL-style と Free モナドの二つのスタイルでの再帰エフェクトを導出する"
date: "2026-12-17"
tags: ["haskell", "effect", "recursion"]
---

> この記事は [Haskell Advent Calendar 2026](https://qiita.com/advent-calendar/2026/haskell) の 17 日目の記事です．

開いた再帰ってありますよね．自分自身を直接参照して呼び出す代わりに，引数として受け取った関数を呼び出すようにする技法です．メモ化の処理を挟み込むなど，再帰の振る舞いを後から差し替えられるようになります．

```haskell
import Data.Function (fix)
import Data.MemoTrie (memoFix) -- MemoTrie package

fib' :: (Int -> Int) -> Int -> Int
fib' self 0 = 0
fib' self 1 = 1
fib' self n = self (n - 1) + self (n - 2)

fib, memoFib :: Int -> Int
fib = fix fib'
memoFib = memoFix fib'
```

ところで，「振る舞いを差し替える」と言えば，あれを連想しませんか？ そうです，エフェクトです．
今回の記事では，開いた再帰で書いたプログラムを少しずつ変形して，再帰もエフェクトとして表せることを見ていきます．

## Reader モナド

`fib'` を変形していきます．まずは引数の順番を入れ替えてみましょう．

```haskell
fib' :: Int -> (Int -> Int) -> Int
```

ぐっと目を凝らすと `Reader` モナド（関数モナド）が見えてきませんか？ 再帰先の関数を環境とした `Reader` モナドです．

```haskell
newtype Reader r a = Reader {runReader :: r -> a}

fib' :: Int -> Reader (Int -> Int) Int
```

`Reader` を使って `fib'` を書き換えましょう．

```haskell
fib' :: Int -> Reader (Int -> Int) Int
fib' 0 = Reader (\self -> 0)
fib' 1 = Reader (\self -> 1)
fib' n = Reader (\self -> self (n - 1) + self (n - 2))

fib :: Int -> Int
fib = fix (\self n -> runReader (fib' n) self)
```

さらに書き換えます．`fib'` のベースケースはちょうど `Reader` の `pure` ですね．

```haskell
fib' 0 = pure 0
fib' 1 = pure 1
```

再帰のケースは，`self` に引数を適用する処理を `recurse` として括り出せば

```haskell
-- i: input, o: output
recurse :: i -> Reader (i -> o) o
recurse x = Reader (\self -> self x)
```

このように書き換えられます．

```haskell
fib' n = do
  r <- recurse (n - 1)
  s <- recurse (n - 2)
  pure (r + s)
```

再帰する意図を `recurse` によって宣言的に表現する，ちょっとした DSL ができました．

```haskell
fib' :: Int -> Reader (Int -> Int) Int
fib' 0 = pure 0
fib' 1 = pure 1
fib' n = do
  r <- recurse (n - 1)
  s <- recurse (n - 2)
  pure (r + s)
```

## MTL-style へ

今の `fib'` は `recurse` 以外に `Reader` に固有の操作を使っていません．それなら，`Reader` に限らず，`recurse` のような操作を実装できる型なら，`fib'` のような再帰的な計算を記述できるのではないでしょうか？
先ほどの `recurse` を一般化して，MTL-style なエフェクトとして再帰を表現してみましょう[^monad_open]．

```haskell
class Recurse i o m | m -> i o where
  recurse :: i -> m o

type MonadRecurse i o m = (Monad m, Recurse i o m)
```

実装はそのままで，`fib'` の型を一般化できます[^nested_recursion]．

```haskell
fib' :: (MonadRecurse Int Int m) => Int -> m Int
fib' 0 = pure 0
fib' 1 = pure 1
fib' n = do
  r <- recurse (n - 1)
  s <- recurse (n - 2)
  pure (r + s)
```

`Reader` は `Recurse` のインスタンスの一つになりました．

```haskell
instance Recurse i o (Reader (i -> o)) where
  recurse :: i -> Reader (i -> o) o
  recurse x = Reader (\self -> self x)
```

他の例として，決まった深さまでしか再帰できないような `Recurse` のインスタンス `DepthBound` を実装してみましょう．
再帰が深すぎる場合には失敗するようにします．

```haskell
type Depth = Int

newtype DepthBound i o a = DepthBound
  { unDepthBound :: (i -> Maybe o) -> Maybe a
  }

instance Functor (DepthBound i o)
instance Applicative (DepthBound i o)
instance Monad (DepthBound i o)

instance Recurse i o (DepthBound i o) where
  recurse :: i -> DepthBound i o o
  recurse x = DepthBound (\self -> self x)

runDepthBound :: (i -> DepthBound i o o) -> Depth -> i -> Maybe o
runDepthBound f = go where
  go d x
    | d <= 0    = Nothing
    | otherwise = unDepthBound (f x) $ go (d - 1)

fibDepthBound :: Depth -> Int -> Maybe Int
fibDepthBound = runDepthBound fib'
```

思い出すと，冒頭の `Int -> Int` を直接渡すバージョンの `fib'` では，失敗といったエフェクトを伴うように再帰を閉じることができませんでした．`Recurse` クラスを用いた方法では，エフェクトを伴うようにも再帰の振る舞いを差し替えられるため，より一般的になっています．

## Free モナドでも

ここまでで MTL-style な再帰エフェクトが手に入りました．
今度は，再帰エフェクトを `Free` モナドでも表してみましょう．

```haskell
data Free f a = Pure a | Free (f (Free f a))
```

再帰エフェクトを表す `Functor` は，以下の `RecurseF`[^indexed_store_comonad] です．`RecurseF` から生成される `Free` モナドは，`Recurse` のインスタンスになります．

```haskell
data RecurseF i o a = RecurseF i (o -> a)
  deriving stock (Functor)

instance Recurse i o (Free (RecurseF i o)) where
  recurse :: i -> Free (RecurseF i o) o
  recurse x = Free (RecurseF x Pure)
```

`RecurseF` は，いずれ再帰呼び出しに渡す引数 `i` と結果を受け取った後の処理 `o -> a` の二つを内部に持ちます．
したがって，`Free (RecurseF i o)` は，再帰のリクエストをノードとし，レスポンスに応じて枝分かれする木になっているわけですね．

```haskell
  fib' @(Free (RecurseF Int Int)) 42
= Free (RecurseF 41 (\r ->
    Free (RecurseF 40 (\s ->
      Pure (r + s)))))
```

`Free` モナドなので，任意の `MonadRecurse` インスタンスに解釈できます．

```haskell
interpret :: (MonadRecurse i o m) => Free (RecurseF i o) a -> m a
interpret (Pure y) = pure y
interpret (Free (RecurseF x k)) = recurse x >>= interpret . k
```

## おわりに

開いた再帰を少しずつ変形して，MTL-style と `Free` モナドの二通りの方法で，再帰をエフェクトとして表せることを見ました．

実はこの記事は，Conor McBride 先生の [Turing-Completeness Totally Free](https://link.springer.com/chapter/10.1007/978-3-319-19797-5_13) を読んで，そのアイデアを自分でも試してみたメモです．
この論文は，定理証明支援系で一般再帰を扱うために `Free` モナドを使おうという内容です．再帰呼び出しをデータとして記録するだけなので，定義を書く段階では停止性証明を後回しにできます．計算の記述と停止性証明を分離できるぜ！というわけです．さらに，その記述から停止性証明に必要な accessibility predicate を自動生成できて，とてもうれしいです．

次の記事では，この `Free` を使った表現を発展させた construction を作った話をします．再帰的定義の記述と停止性証明を分離しつつ，コンパイル後にはただの開いた再帰に落ちる，というものです．

この記事で紹介した Haskell コード全体は [Gist](https://gist.github.com/wasabi315/a3a64061cd6eb5cecca1fbc73e04f3d4) に置いてあります．

## 今日の一曲

<iframe
  class="youtube-embed"
  width="560"
  height="315"
  src="https://www.youtube-nocookie.com/embed/Yvtb2kflZNs"
  title="今日の一曲 — YouTube"
  loading="lazy"
  allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
  referrerpolicy="strict-origin-when-cross-origin"
  allowfullscreen
></iframe>

[^monad_open]: 同様の型クラスは，Jon Sterling 先生の [monad-open パッケージ](https://hackage.haskell.org/package/monad-open)でも定義されています．

[^nested_recursion]: この `fib'` は `Monad` より弱い `Applicative` の制約だけで書けます．一方，再帰呼び出しの結果を次の再帰呼び出しの引数に使う，いわゆる nested recursion を扱うには `Monad` が必要です．

[^indexed_store_comonad]: この型は indexed store comonad として知られています．この型から生成される [free applicative](https://hackage.haskell.org/package/free-5.2/docs/Control-Applicative-Free.html) は，non-regular なデータ型として有名な [`FunList`](https://twanvl.nl/blog/haskell/non-regular1) と[同型です](https://bartoszmilewski.com/2018/10/12/trading-funlists-at-a-bazaar-with-yoneda/)．さらに，lens ライブラリ内部では `FunList` と同型な [`Bazaar`](https://hackage-content.haskell.org/package/lens-5.3.6/docs/Control-Lens-Internal-Bazaar.html#t:Bazaar) が使われています．(Non-nested) recursion と optics の間に何かつながりがあるのでしょうか？
