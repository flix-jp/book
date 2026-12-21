# 検査付き型キャストとエフェクトキャスト

> 💡 **お知らせ**: このドキュメントはAIによって翻訳されています。表現に違和感がある場合は、[原文（英語）](https://doc.flix.dev/checked-casts.html)を参照するか、[翻訳にご協力](https://github.com/flix-jp/book/edit/master/src/checked-casts.md)ください。

Flix は 2 つの _安全な_ アップキャスト(upcast)構文をサポートしています：

- 検査付き*型*キャスト: `checked_cast(exp)`
- 検査付き*エフェクト*キャスト: `checked_ecast(exp)`

> **注意:** `checked_cast` と `checked_ecast` の式は _安全_ であることが保証されています。Flix コンパイラは、すべての検査付きキャストが決して失敗しないことをコンパイル時に検査します。

## 検査付き型キャスト

次のプログラム：

```flix
import java.lang.Object

def main(): Unit =
    let s = "Hello World";
    let _: Object = s;
    ()
```

はコンパイルできません：

```
-- Type Error [E7796] -------------------------------------------- src/Main.flix

>> Unexpected type: expected 'java.lang.Object', found 'String'.

5 |     let _: Object = s;
                        ^
                        unexpected type
```

なぜなら、Flix では `String` 型は `Object` のサブタイプ _ではない_ からです。

検査付き型キャストを使えば、`String` から `Object` へ安全にアップキャストできます：

```flix
import java.lang.Object

def main(): Unit =
    let s = "Hello World";
    let _: Object = checked_cast(s);
    ()
```

`checked_cast` 構文を使うと、任意の Java 型をそのスーパータイプのいずれかへ安全にアップキャストできます：

```flix
let _: Object       = checked_cast("Hello World");
let _: CharSequence = checked_cast("Hello World");
let _: Serializable = checked_cast("Hello World");
let _: Object       = checked_cast(null);
let _: String       = checked_cast(null);
```

## 検査付きエフェクトキャスト

次のプログラム：

```flix
def f(): Int32 \ IO = 42

def main(): Unit \ IO =
    println(f())
```

はコンパイルできません：

```
-- Type Error [E6217] -------------------------------------------- src/Main.flix

1 | def f(): Int32 \ IO = 42
                     ^^
                     Unused effect: 'IO'

Explanation: To fix this, either remove 'IO' from the signature
or use the effect in the function body
```

なぜなら、Flix ではトップレベル関数は、その本体が持たないエフェクトを宣言できないからです。具体的には、`f` は `IO` エフェクトを宣言していますが、その本体は純粋です。

検査付きエフェクトキャストを使えば、純粋な式を不純な式へ安全にアップキャストできます：

```flix
def f(): Int32 \ IO = checked_ecast(42)
```

`checked_ecast` 構文によって、`42` が `IO` エフェクトを持っているかのように扱うことができます。これは、トレイトなどによって関数のシグネチャが固定されている一方で、その実装は純粋であるような場合に便利です。

## 関数型

`checked_cast` と `checked_ecast` のいずれの構文も、関数型に対しては機能しません。

例えば、次のコードは動作しません：

```flix
let f: Unit -> Object = checked_cast(() -> "Hello World")
```

これは関数型 `Unit -> String` を `Unit -> Object` へキャストしようとしているためです。

代わりに、次のように書くべきです：

```flix
let f: Unit -> Object = (() -> checked_cast("Hello World"))
```

こちらは `String` を `Object` へ直接キャストしているからです。

<!--
# Checked Type and Effect Casts

Flix supports two _safe_ upcast constructs:

- A checked *type* cast: `checked_cast(exp)`, and 
- A checked *effect* cast `checked_ecast(exp)`.

> **Note:** The `checked_cast` and `checked_ecast` expressions are guaranteed to
> be _safe_. The Flix compiler will check at compile-time that every checked
> cast cannot go wrong. 

## Checked Type Casts

The following program:

```flix
import java.lang.Object

def main(): Unit =
    let s = "Hello World";
    let _: Object = s;
    ()
```

does not compile:

```
-- Type Error [E7796] -------------------------------------------- src/Main.flix

>> Unexpected type: expected 'java.lang.Object', found 'String'.

5 |     let _: Object = s;
                        ^
                        unexpected type
```

because in Flix the `String` type is _not_ a subtype of `Object`.

We can use a checked type cast to safely upcast from `String` to `Object`:

```flix
import java.lang.Object

def main(): Unit =
    let s = "Hello World";
    let _: Object = checked_cast(s);
    ()
```

We can use the `checked_cast` construct to safely upcast any Java type to one of
its super-types:

```flix
let _: Object       = checked_cast("Hello World");
let _: CharSequence = checked_cast("Hello World");
let _: Serializable = checked_cast("Hello World");
let _: Object       = checked_cast(null);
let _: String       = checked_cast(null);
```

## Checked Effect Casts

The following program:

```flix
def f(): Int32 \ IO = 42

def main(): Unit \ IO =
    println(f())
```

does not compile:

```
-- Type Error [E6217] -------------------------------------------- src/Main.flix

1 | def f(): Int32 \ IO = 42
                     ^^
                     Unused effect: 'IO'

Explanation: To fix this, either remove 'IO' from the signature
or use the effect in the function body
```

because in Flix a top-level function cannot declare an effect that its body does
not have. Specifically, `f` is declared with the `IO` effect, but its body is
pure.

We can use a checked effect cast to safely upcast a pure expression to an
impure expression:

```flix
def f(): Int32 \ IO = checked_ecast(42)
```

The `checked_ecast` construct allows us to pretend that `42` has the `IO`
effect. This is useful when the signature of a function is fixed, for example by
a trait, but its implementation is pure.

## Function Types

Neither the `checked_cast` nor the `checked_ecast` constructs work on function types. 

For example, the following does not work:

```flix
let f: Unit -> Object = checked_cast(() -> "Hello World")
```

because it tries to cast the function type `Unit -> String` to `Unit ->
Object`.

Instead, we should write:

```flix
let f: Unit -> Object = (() -> checked_cast("Hello World"))
```

because it directly casts `String` to `Object`.
-->
