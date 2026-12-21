# JVM パッケージ

> 💡 **お知らせ**: このドキュメントはAIによって翻訳されています。表現に違和感がある場合は、[原文（英語）](https://doc.flix.dev/jvm-package.html)を参照するか、[翻訳にご協力](https://github.com/flix-jp/book/edit/master/src/jvm-package.md)ください。

[flix/jvm](https://github.com/flix/jvm) パッケージは、Java の値を扱うための関数を提供します。`null` の処理、ボックス化とアンボックス化、そして Flix と Java の値の相互変換のための関数です。

## パッケージの追加

パッケージは、マニフェストの `[dependencies]` セクションで宣言します：

```toml
[dependencies]
"github:flix/jvm" = { version = "0.4.0", mount = "jvm", security = "unrestricted" }
```

[依存関係の信頼](./trusting-dependencies.md) で説明したように、このパッケージは Java のクラスをインポートするため `unrestricted` でなければなりません。`install` コマンドは security context を宣言しないので、`install flix/jvm` でパッケージを追加した場合は、マニフェストを編集して security context を設定します。

[依存関係の使用](./using-dependencies.md) で説明したように、パッケージのモジュールにはその mount を通じてアクセスします。[API ドキュメント](https://flix.github.io/jvm/) に、それらに含まれるすべてのものが一覧になっています。

## null 値

Flix には `null` 値がありませんが、Java のメソッドが `null` を返すことがあります。例えば `BufferedReader` の `readLine` メソッドは、それ以上入力がない場合に `null` を返します。`Null.toOption` 関数は、そのような値を `Option` に変換します：

```flix
use jvm::Null
import java.io.BufferedReader
import java.io.InputStreamReader
import java.lang.System

def main(): Unit \ IO =
    let reader = new BufferedReader(new InputStreamReader(System.in));
    match Null.toOption(reader.readLine()) {
        case Some(line) => println("Read: ${line}")
        case None       => println("No input.")
    }
```

`Null` モジュールには 4 つの関数があります：

| 関数                         | 戻り値                                           |
|-----------------------------|-------------------------------------------------|
| `Null.isNull(x)`            | `x` が `null` であれば `true`。                   |
| `Null.toOption(x)`          | `x` が非 null であれば `Some(x)`、そうでなければ `None`。 |
| `Null.toResult(e, x)`       | `x` が非 null であれば `Ok(x)`、そうでなければ `Err(e)`。 |
| `Null.getWithDefault(d, x)` | `x` が非 null であれば `x`、そうでなければ `d`。      |

## ボックス化

`Box` トレイトは `box` 関数と `unbox` 関数を持ち、各プリミティブ型に対するインスタンスがあります。これを使って、すべてのプリミティブ型で動作する関数を書くことができます：

```flix
use jvm::Box.Box

def boxAll(l: List[a]): List[Box.Boxed[a]] with Box[a] =
    List.map(Box.box, l)
```

ここで `Box.Boxed[a]` は、ボックス化された値の Java クラスです。`Int32` に対しては `Integer`、`Int64` に対しては `Long`、といった具合です。型が分かっている場合は、[ボックス化とアンボックス化](./boxing-and-unboxing.md) で説明したように、このパッケージを必要としません。

## 値の変換

`toJava` 関数は Flix の値を Java の値に変換し、`fromJava` 関数は Java の値を Flix の値に変換します：

```flix
use jvm::ToJava.toJava
use jvm::FromJava.fromJava

def main(): Unit \ IO =
    let o = toJava(Some("Hello"));       // Optional[String]
    let r: Option[String] = fromJava(o);
    println(r)
```

結果の型を明記しているのは、その結果の型によって変換方法が選ばれるからです。

これら 2 つの関数は、次の型の間で変換を行います：

| Flix の型                           | Java の型                           |
|------------------------------------|------------------------------------|
| `Bool`                             | `Boolean`                          |
| `Char`                             | `Character`                        |
| `Float32`、`Float64`                | `Float`、`Double`                   |
| `Int8`、`Int16`、`Int32`、`Int64`    | `Byte`、`Short`、`Integer`、`Long`   |
| `BigInt`                           | `BigInteger`                       |
| `BigDecimal`                       | `BigDecimal`                       |
| `String`                           | `String`                           |
| `Option[a]`                        | `java.util.Optional[a]`            |
| `List[a]`、`Chain[a]`、`Vector[a]`   | `java.util.List[a]`                |
| `Nel[a]`、`Nec[a]`                  | `java.util.List[a]`（Java への変換のみ） |
| `Set[a]`                           | `java.util.Set[a]`                 |
| `Map[k, v]`                        | `java.util.Map[k, v]`              |

リスト、set、map の変換については、[Java のコレクション](./java-collections.md) で説明しています。

<!--
# The JVM Package

The [flix/jvm](https://github.com/flix/jvm) package has functions for working with
Java values: for handling `null`, for boxing and unboxing, and for converting
between Flix and Java values.

## Adding the Package

We declare the package in the `[dependencies]` section of the manifest:

```toml
[dependencies]
"github:flix/jvm" = { version = "0.4.0", mount = "jvm", security = "unrestricted" }
```

The package must be `unrestricted`, because it imports Java classes, as described
in [Trusting Dependencies](./trusting-dependencies.md). The `install` command
declares no security context, so if we add the package with `install flix/jvm`, we
set the security context by editing the manifest.

We reach the modules of the package through its mount, as described in
[Using Dependencies](./using-dependencies.md). The
[API documentation](https://flix.github.io/jvm/) lists everything in them.

## Null Values

Flix has no `null` value, but a Java method may return one. For example, the
`readLine` method of a `BufferedReader` returns `null` when there is no more
input. The `Null.toOption` function turns such a value into an `Option`:

```flix
use jvm::Null
import java.io.BufferedReader
import java.io.InputStreamReader
import java.lang.System

def main(): Unit \ IO =
    let reader = new BufferedReader(new InputStreamReader(System.in));
    match Null.toOption(reader.readLine()) {
        case Some(line) => println("Read: ${line}")
        case None       => println("No input.")
    }
```

The `Null` module has four functions:

| Function                    | Returns                                         |
|-----------------------------|-------------------------------------------------|
| `Null.isNull(x)`            | `true` if `x` is `null`.                        |
| `Null.toOption(x)`          | `Some(x)` if `x` is non-null, otherwise `None`. |
| `Null.toResult(e, x)`       | `Ok(x)` if `x` is non-null, otherwise `Err(e)`. |
| `Null.getWithDefault(d, x)` | `x` if `x` is non-null, otherwise `d`.          |

## Boxing

The `Box` trait has the functions `box` and `unbox`, and an instance for each
primitive type. We can use it to write a function that works for every primitive
type:

```flix
use jvm::Box.Box

def boxAll(l: List[a]): List[Box.Boxed[a]] with Box[a] =
    List.map(Box.box, l)
```

Here `Box.Boxed[a]` is the Java class of the boxed values: `Integer` for `Int32`,
`Long` for `Int64`, and so on. When the type is known, we need no package, as
described in [Boxing and Unboxing](./boxing-and-unboxing.md).

## Converting Values

The `toJava` function converts a Flix value to a Java value, and the `fromJava`
function converts a Java value to a Flix value:

```flix
use jvm::ToJava.toJava
use jvm::FromJava.fromJava

def main(): Unit \ IO =
    let o = toJava(Some("Hello"));       // Optional[String]
    let r: Option[String] = fromJava(o);
    println(r)
```

We write the type of `r`, because the type of the result selects the conversion.

The two functions convert between the following types:

| Flix Type                          | Java Type                          |
|------------------------------------|------------------------------------|
| `Bool`                             | `Boolean`                          |
| `Char`                             | `Character`                        |
| `Float32`, `Float64`               | `Float`, `Double`                  |
| `Int8`, `Int16`, `Int32`, `Int64`  | `Byte`, `Short`, `Integer`, `Long` |
| `BigInt`                           | `BigInteger`                       |
| `BigDecimal`                       | `BigDecimal`                       |
| `String`                           | `String`                           |
| `Option[a]`                        | `java.util.Optional[a]`            |
| `List[a]`, `Chain[a]`, `Vector[a]` | `java.util.List[a]`                |
| `Nel[a]`, `Nec[a]`                 | `java.util.List[a]`, to Java only  |
| `Set[a]`                           | `java.util.Set[a]`                 |
| `Map[k, v]`                        | `java.util.Map[k, v]`              |

[Java Collections](./java-collections.md) describes the conversion of lists, sets,
and maps.
-->
