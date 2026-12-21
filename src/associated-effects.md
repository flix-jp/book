# 関連エフェクト

> 💡 **お知らせ**: このドキュメントはAIによって翻訳されています。表現に違和感がある場合は、[原文（英語）](https://doc.flix.dev/associated-effects.html)を参照するか、[翻訳にご協力](https://github.com/flix-jp/book/edit/master/src/associated-effects.md)ください。

これまで、関連型(Associated types)によって、各インスタンスが関連型に対する具体的な型を指定できるようになり、トレイトの柔軟性が高まることを見てきました。関連*エフェクト*(Associated effects)も同じ仕組みで動作しますが、対象となるのはエフェクトです。

関連エフェクトの必要性を、簡単な例で説明します。

割り算ができる型のためのトレイトを定義できます：

```flix
trait Dividable[t] {
    pub def div(x: t, y: t): t
}
```

そして、例えば `Float32` や `Int32` に対してこのトレイトを実装できます：

```flix
instance Dividable[Float32] {
    pub def div(x: Float32, y: Float32): Float32 = x / y
}

instance Dividable[Int32] {
    pub def div(x: Int32, y: Int32): Int32 = x / y
}
```

しかし、ゼロ除算はどうすればよいのでしょうか？例外を発生させ、それを型・エフェクトシステムに追跡させたいとします。次のように書きたいところです：

```flix
pub eff DivByZero {
    def raise(): Void
}

instance Dividable[Int32] {
    pub def div(x: Int32, y: Int32): Int32 \ DivByZero = 
        if (y == 0) DivByZero.raise() else x / y
}
```

しかし残念ながら、これはうまくいきません：

```
-- Instance Error [E2518] ---------------------------------------- src/Main.flix

>> Mismatched signature 'div' in instance declaration for trait 'Dividable'.

14 |     pub def div(x: Int32, y: Int32): Int32 \ DivByZero = 
                 ^^^
                 signature mismatch

Expected: Int32 -> (Int32 -> Int32) with Dividable[Int32]
Actual:   Int32 -> (Int32 -> Int32 \ DivByZero) with Dividable[Int32]

Explanation: The implementation must match the signature declared in the trait.
```

コンパイラが説明しているとおり、問題はトレイト `Dividable` における `div` の定義が純粋（pure）として宣言されていることです。そのため、例外を発生させることは許されません。`Dividable.div` のシグネチャを変更することもできますが、それは `Float32` インスタンスにとって問題になります。なぜなら、`Float32` のゼロ除算は `NaN` を返すのであって、例外を発生させないからです。

解決策は、関連エフェクトを使うことです。そうすれば、`Int32` のインスタンスは `DivByZero` 例外が発生する可能性があることを指定でき、一方で `Float32` のインスタンスは純粋のままでいられます。`Dividable` に関連エフェクト `Aef` を追加します：

```flix
trait Dividable[t] {
    type Aef: Eff
    pub def div(x: t, y: t): t \ Dividable.Aef[t]
}
```

そして、`Float32` と `Int32` のインスタンスを再実装します：

```flix
instance Dividable[Float32] {
    type Aef = {} // 例外なし。ゼロ除算は NaN を返します。
    pub def div(x: Float32, y: Float32): Float32 = x / y
}

instance Dividable[Int32] {
    type Aef = { DivByZero }
    pub def div(x: Int32, y: Int32): Int32 \ DivByZero = 
        if (y == 0) DivByZero.raise() else x / y
}
```

## 関連エフェクトとリージョン

関連エフェクトは、リージョンと組み合わせて使いたくなることがよくあります。

標準ライブラリにある `ForEach` トレイトを思い出してください：

```flix
trait ForEach[t] {
    type Elm: Type
    type Aef: Eff = {}
    pub def forEach(f: ForEach.Elm[t] -> Unit \ ef, t: t): Unit \ ef + ForEach.Aef[t]
}
```

このトレイトには、`List[a]` や `Map[k, v]` のようなイミュータブルなコレクションに対するインスタンスだけでなく、`MutList[a, r]` や `MutSet[a, r]` のようなミュータブルなコレクションに対するインスタンスもあります。ミュータブルなコレクションを走査すると、ヒープからの読み取りが発生します。たとえば `MutList.forEach` には `Read[r]` エフェクトがあります。もし `forEach` のシグネチャが関数 `f` の `ef` エフェクトしか許可していなければ、`MutList[a, r]` に対するインスタンスを定義することはできません。これが、このトレイトが関連エフェクト `Aef` を持つ理由です。各インスタンスは、自分のコレクションを走査する際のエフェクトを指定します。

`Aef` がエフェクトであることを、カインド注釈(Kind annotation) `Aef: Eff` によって指定する必要があります。カインドを指定しない場合はデフォルトで `Type` になりますが、ここで求めているのはそれではありません。また、このトレイトは `Aef` にデフォルト値 `{}` を与えているため、`Aef` を定義しないインスタンスは純粋になります。

`List[a]` のインスタンスは、このデフォルトを使用します：

```flix
instance ForEach[List[a]] {
    type Elm = a
    pub def forEach(f: a -> Unit \ ef, t: List[a]): Unit \ ef = List.forEach(f, t)
}
```

一方、`MutList[a, r]` のインスタンスでは `Aef` を定義します：

```flix
instance ForEach[MutList[a, r]] {
    type Elm = a
    type Aef = Read[r]
    pub def forEach(f: a -> Unit \ ef, l: MutList[a, r]): Unit \ ef + Read[r] =
        MutList.forEach(f, l)
}
```

`List[a]` のインスタンスは純粋である一方、`MutList[a, r]` のインスタンスはリージョン `r` にヒープエフェクトがあることを指定していることに注目してください。

<!--
# Associated Effects

We have seen how associated types increase the flexibility of traits by allowing
each instance to specify concrete types for the associated types. Associated
_effects_ work in the same manner, but concern effects. 

We motivate the need for associated effects with a simple example.

We can define a trait for types that can be divided:

```flix
trait Dividable[t] {
    pub def div(x: t, y: t): t
}
```

and we can implement the trait for e.g. `Float32` and `Int32`:

```flix
instance Dividable[Float32] {
    pub def div(x: Float32, y: Float32): Float32 = x / y
}

instance Dividable[Int32] {
    pub def div(x: Int32, y: Int32): Int32 = x / y
}
```

But what about division-by-zero? Assume we want to raise an exception and have
it tracked by the type and effect system. We would like to write:

```flix
pub eff DivByZero {
    def raise(): Void
}

instance Dividable[Int32] {
    pub def div(x: Int32, y: Int32): Int32 \ DivByZero = 
        if (y == 0) DivByZero.raise() else x / y
}
```

But unfortunately this does not quite work:

```
-- Instance Error [E2518] ---------------------------------------- src/Main.flix

>> Mismatched signature 'div' in instance declaration for trait 'Dividable'.

14 |     pub def div(x: Int32, y: Int32): Int32 \ DivByZero = 
                 ^^^
                 signature mismatch

Expected: Int32 -> (Int32 -> Int32) with Dividable[Int32]
Actual:   Int32 -> (Int32 -> Int32 \ DivByZero) with Dividable[Int32]

Explanation: The implementation must match the signature declared in the trait.
```

The problem, as the compiler explains, is that the definition of `div` in the
trait `Dividable` is declared as pure. Hence we are not allowed to raise an
exception. We could change the signature of `Dividable.div`, but that would be
problematic for the `Float32` instance, because division-by-zero returns `NaN`
and does not raise an exception. 

The solution is to use an associated effect: then the instance for `Int32` can
specify that a `DivByZero` exception may be raised whereas the instance for
`Float32` can be pure. We add an associated effect `Aef` to `Dividable`: 

```flix
trait Dividable[t] {
    type Aef: Eff
    pub def div(x: t, y: t): t \ Dividable.Aef[t]
}
```

and we re-implement the instances for `Float32` and `Int32`:

```flix
instance Dividable[Float32] {
    type Aef = {} // No exception, div-by-zero yields NaN.
    pub def div(x: Float32, y: Float32): Float32 = x / y
}

instance Dividable[Int32] {
    type Aef = { DivByZero }
    pub def div(x: Int32, y: Int32): Int32 \ DivByZero = 
        if (y == 0) DivByZero.raise() else x / y
}
```

## Associated Effects and Regions

We often want to use associated effects in combination with regions.

Recall the `ForEach` trait from the Standard Library:

```flix
trait ForEach[t] {
    type Elm: Type
    type Aef: Eff = {}
    pub def forEach(f: ForEach.Elm[t] -> Unit \ ef, t: t): Unit \ ef + ForEach.Aef[t]
}
```

The trait has instances for immutable collections, such as `List[a]` and
`Map[k, v]`, but also for mutable collections, such as `MutList[a, r]` and
`MutSet[a, r]`. Iterating through a mutable collection reads from the heap: for
example, `MutList.forEach` has the effect `Read[r]`. If the signature of
`forEach` only permitted the effect `ef` of the function `f`, there could be no
instance for `MutList[a, r]`. This is why the trait has the associated effect
`Aef`: each instance specifies the effect of iterating through its collection.

We must specify that `Aef` is an effect with the kind annotation `Aef: Eff`. If
we don't specify the kind then it defaults to `Type` which is not what we want
here. The trait also gives `Aef` the default `{}`, so an instance that does not
define `Aef` is pure.

The instance for `List[a]` uses the default:

```flix
instance ForEach[List[a]] {
    type Elm = a
    pub def forEach(f: a -> Unit \ ef, t: List[a]): Unit \ ef = List.forEach(f, t)
}
```

whereas the instance for `MutList[a, r]` defines `Aef`:

```flix
instance ForEach[MutList[a, r]] {
    type Elm = a
    type Aef = Read[r]
    pub def forEach(f: a -> Unit \ ef, l: MutList[a, r]): Unit \ ef + Read[r] =
        MutList.forEach(f, l)
}
```

Notice how the instance for `List[a]` is pure, whereas the instance for
`MutList[a, r]` specifies that there is a heap effect in region `r`.
-->
