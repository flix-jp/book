# 高カインド型

> 💡 **お知らせ**: このドキュメントはAIによって翻訳されています。表現に違和感がある場合は、[原文（英語）](https://doc.flix.dev/higher-kinded-types.html)を参照するか、[翻訳にご協力](https://github.com/flix-jp/book/edit/master/src/higher-kinded-types.md)ください。

Flix は[高カインド型(Higher-kinded types)](https://en.wikipedia.org/wiki/Kind_(type_theory))をサポートしています。そのため、トレイトは*型コンストラクタ(Type constructor)*を抽象化できます。

例えば、標準ライブラリの `Functor` トレイトは、`m[a]` という形をした任意のコレクションに対する map 処理を表現しています。ここで、`m` はカインド `Type -> Type` の型コンストラクタであり、`a` はカインド `Type` の要素型です：

```flix
trait Functor[m: Type -> Type] {
    pub def map(f: a -> b \ ef, x: m[a]): m[b] \ ef
}
```

高カインド型を使うには、Flix はカインド注釈(Kind annotation)を書くことを*要求*します。つまり、`Functor` が型コンストラクタを抽象化していることを Flix に伝えるために、トレイトは `m: Type -> Type` と宣言する必要があります。

`Functor` はすでに定義されているため、私たち自身が定義する必要はありません。標準ライブラリは `Option` に対して `Functor` を実装しています：

```flix
instance Functor[Option] {
    pub def map(f: a -> b \ ef, o: Option[a]): Option[b] \ ef = Option.map(f, o)
}
```

また、`List` に対しても実装しています：

```flix
instance Functor[List] {
    pub def map(f: a -> b \ ef, l: List[a]): List[b] \ ef = List.map(f, l)
}
```

## Flix のカインド

Flix は以下のカインドをサポートしています：

- `Type`: Flix の型のカインド。
    - 例：`Int32`、`String`、`List[Int32]`。
- `RecordRow`: レコードで使われる行のカインド。
    - 例：`{x = Int32, y = Int32 | r}` において、型変数 `r` はカインド `RecordRow` を持ちます。
- `SchemaRow`: 第一級 Datalog 制約で使われる行のカインド。
    - 例：`#{P(Int32, Int32) | r}` において、型変数 `r` はカインド `SchemaRow` を持ちます。

Flix は通常、カインドを推論できます。例えば、次のように書くと：

```flix
def sum(r: {x = t, y = t | r}): t with Add[t] = r#x + r#y
```

`t: Type` と `r: RecordRow` というカインドが自動的に推論されます。

次のように明示的に指定することもできます：

```flix
def sum[t: Type, r: RecordRow](r: {x = t, y = t | r}): t with Add[t] = r#x + r#y
```

しかし、このスタイルは慣用的とは見なされません。

Flix が明示的なカインド注釈を要求するのは、次の 4 つの状況です：

- enum 上の、`Type` 以外のカインドを持つ型パラメータ。
- 型エイリアス上の、`Type` 以外のカインドを持つ型パラメータ。
- トレイト上の、`Type` 以外のカインドを持つ型パラメータ。
- トレイト内の、`Type` 以外のカインドを持つ型メンバ。

カインド注釈が必要になる最も一般的なシナリオは、型パラメータや型メンバがエフェクトを取りうるようにしたい場合です。

## 高カインド型と関連型の比較

実際のところ、高カインド型と関連型は、よく似た抽象を定義するために使うことができます。

例えば、これまで見てきたように、標準ライブラリは `ForEach` トレイトを*関連型*を使って次のように定義しています：

```flix
trait ForEach[t] {
    type Elm: Type
    type Aef: Eff = {}
    pub def forEach(f: ForEach.Elm[t] -> Unit \ ef, t: t): Unit \ ef + ForEach.Aef[t]
}
```

このトレイトは、代わりに `Functor` のような*高カインド型*、すなわち型パラメータ `t: Type -> Type` と、`t[a]` という形のコレクションを受け取る `forEach` 関数を使って定義することもできたはずです。

`ForEach` の場合は、関連型を使った定義の方が柔軟です。関連する要素型を `Char` として、`String` に対するインスタンスを実装できるからです。しかし、高カインド型も依然として有用です。注目すべきは、`Functor` トレイトにおける `m` のカインドによって、すべての `Functor` 実装が構造を保存することが保証される点です。つまり、例えば `Option[a]` に対して `map` を適用すると、必ず `Option[b]` が返ってくることが分かります。

<!--
# Higher-Kinded Types

Flix supports [higher-kinded
types](https://en.wikipedia.org/wiki/Kind_(type_theory)), hence traits can
abstract over _type constructors_.

For example, the `Functor` trait from the Standard Library captures mapping over
any collection of the shape `m[a]` where `m` is a type constructor of kind
`Type -> Type` and `a` is the element type of kind `Type`:

```flix
trait Functor[m: Type -> Type] {
    pub def map(f: a -> b \ ef, x: m[a]): m[b] \ ef
}
```

To use higher-kinded types Flix _requires_ us to provide kind annotations, i.e.
the trait has to declare `m: Type -> Type` to inform Flix that `Functor`
abstracts over type constructors.

Since `Functor` is already defined, we do not declare it ourselves. The Standard
Library implements `Functor` for `Option`:

```flix
instance Functor[Option] {
    pub def map(f: a -> b \ ef, o: Option[a]): Option[b] \ ef = Option.map(f, o)
}
```

and for `List`:

```flix
instance Functor[List] {
    pub def map(f: a -> b \ ef, l: List[a]): List[b] \ ef = List.map(f, l)
}
```

## The Flix Kinds

Flix supports the following kinds:

- `Type`: The kind of Flix types.
    - e.g. `Int32`, `String`, and `List[Int32]`.
- `RecordRow`: The kind of rows used in records
    - e.g. in `{x = Int32, y = Int32 | r}` the type variable `r` has kind `RecordRow`.
- `SchemaRow`: The kind of rows used in first-class Datalog constraints
    - e.g. in `#{P(Int32, Int32) | r}` the type variable `r` has kind `SchemaRow`.

Flix can usually infer kinds. For example, we can write:

```flix
def sum(r: {x = t, y = t | r}): t with Add[t] = r#x + r#y
```

and have the kinds of `t: Type` and `r: RecordRow` automatically inferred.

We can also explicitly specify them as follows:

```flix
def sum[t: Type, r: RecordRow](r: {x = t, y = t | r}): t with Add[t] = r#x + r#y
```

but this style is not considered idiomatic.

Flix requires explicit kind annotations in four situations:

- For type parameters of non-Type kind on enums.
- For type parameters of non-Type kind on type aliases.
- For type parameters of non-Type kind on traits.
- For type members of a non-Type kind in a trait.

The most common scenario where you will need a kind annotation is when you want
a type parameter or type member to range over an effect.

## Higher-Kinded Types vs. Associated Types

In practice higher-kinded types and associated types can be used to define
similar abstractions.

For example, as we have seen, the Standard Library defines the `ForEach` trait
with an _associated type_:

```flix
trait ForEach[t] {
    type Elm: Type
    type Aef: Eff = {}
    pub def forEach(f: ForEach.Elm[t] -> Unit \ ef, t: t): Unit \ ef + ForEach.Aef[t]
}
```

The trait could instead have been defined with a _higher-kinded type_, like
`Functor`: with a type parameter `t: Type -> Type` and a `forEach` function that
takes a collection of type `t[a]`.

In the case of `ForEach`, the definition with an associated type is more
flexible, since we can implement an instance for `String` with associated
element type `Char`. However, higher-kinded types are still useful. Notably the
kind of `m` in the `Functor` trait ensures that every `Functor` implementation
is structure preserving. That is, we know that when we `map` over e.g. an
`Option[a]` then we get back an `Option[b]`.
-->
