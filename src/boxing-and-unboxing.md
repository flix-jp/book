# ボックス化とアンボックス化

> 💡 **お知らせ**: このドキュメントはAIによって翻訳されています。表現に違和感がある場合は、[原文（英語）](https://doc.flix.dev/boxing-and-unboxing.html)を参照するか、[翻訳にご協力](https://github.com/flix-jp/book/edit/master/src/boxing-and-unboxing.md)ください。

Flix では、プリミティブ型とその Java のラッパークラスは異なる型です。`Int32` は `Integer` ではありません。この両者の変換は、ボックス化とアンボックス化によって行います。

## ボックス化

次の例は、プリミティブな整数をボックス化する方法を示しています：

```flix
def f(x: Int32): String =
    let i = Int32.valueOf(x); // Integer
    i.toString()
```

ここで `Int32.valueOf(x)` の呼び出しは `Integer` オブジェクトを返します。`i` はオブジェクトなので、`toString` を呼び出すことができます。

## アンボックス化

次の例は、2 つの Java の `Integer` オブジェクトをアンボックス化する方法を示しています：

```flix
import java.lang.Integer

def sum(x: Integer, y: Integer): Int32 =
    Int32.intValue(x) + Int32.intValue(y)
```

ここで `Int32.intValue` の呼び出しは `Int32` のプリミティブ値を返します。

ボックス化とアンボックス化はどちらも純粋な操作です。すべてのプリミティブ型には、このような関数のペアが用意されています。たとえば `Int64.valueOf` と `Int64.longValue`、`Bool.valueOf` と `Bool.booleanValue` などです。

## プリミティブ値を Java に渡す

オブジェクトを引数に取る Java のメソッドにプリミティブ値を渡すとき、Flix はその値を自動的にボックス化します：

```flix
import java.util.ArrayList

def main(): Unit \ IO =
    let l: ArrayList[Int32] = new ArrayList();
    discard l.add(42);
    println(l.get(0))
```

ここで `l` は `Int32` の値を格納する Java のリストです。Flix は `add` の引数をボックス化し、`get` の戻り値をアンボックス化します。

> **注意:** [JVM パッケージ](./jvm-package.md)の `Box` トレイトを使うと、任意のプリミティブ型の値をボックス化・アンボックス化できます。

<!--
# Boxing and Unboxing

In Flix, a primitive type and its Java wrapper class are different types: an
`Int32` is not an `Integer`. We convert between the two by boxing and unboxing.

## Boxing

The following example shows how to box a primitive integer:

```flix
def f(x: Int32): String =
    let i = Int32.valueOf(x); // Integer
    i.toString()
```

Here the call to `Int32.valueOf(x)` returns an `Integer` object. Since `i` is an
object, we can call `toString` on it.

## Unboxing

The following example shows how to unbox two Java `Integer` objects:

```flix
import java.lang.Integer

def sum(x: Integer, y: Integer): Int32 =
    Int32.intValue(x) + Int32.intValue(y)
```

Here the call to `Int32.intValue` returns an `Int32` primitive value.

Boxing and unboxing are pure operations. Every primitive type has such a pair of
functions: `Int64.valueOf` and `Int64.longValue`, `Bool.valueOf` and
`Bool.booleanValue`, and so on.

## Passing Primitive Values to Java

When we pass a primitive value to a Java method that takes an object, Flix boxes
the value for us:

```flix
import java.util.ArrayList

def main(): Unit \ IO =
    let l: ArrayList[Int32] = new ArrayList();
    discard l.add(42);
    println(l.get(0))
```

Here `l` is a Java list of `Int32` values: Flix boxes the argument of `add` and
unboxes the result of `get`.

> **Note:** The `Box` trait of the [JVM package](./jvm-package.md) boxes and
> unboxes a value of any primitive type.
-->
