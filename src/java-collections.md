# Java のコレクション

> 💡 **お知らせ**: このドキュメントはAIによって翻訳されています。表現に違和感がある場合は、[原文（英語）](https://doc.flix.dev/java-collections.html)を参照するか、[翻訳にご協力](https://github.com/flix-jp/book/edit/master/src/java-collections.md)ください。

[JVM パッケージ](./jvm-package.md)は、`toJava` 関数と `fromJava` 関数によって、Flix のコレクションと Java のコレクションを相互に変換します。

## Flix から Java へ

`toJava` 関数は、Flix のコレクションを Java のコレクションに変換します：

```flix
use jvm::ToJava.toJava

def main(): Unit \ IO =
    let l = toJava(List#{"a", "b", "c"});     // java.util.List[String]
    let s = toJava(Set#{1, 2, 3});            // java.util.Set[Int32]
    let m = toJava(Map#{"a" => 1, "b" => 2}); // java.util.Map[String, Int32]
    println(l.get(0));
    println(s.contains(2));
    println(m.get("b"))
```

この関数は新しい Java のコレクションを構築し、その要素をコピーします。そのため、少なくとも線形時間がかかり、`IO` エフェクトを持ちます。結果は通常の Java コレクションであり、変更することもできます。

Flix の `Set` は `TreeSet` になり、Flix の `Map` は `TreeMap` になります。どちらも、Flix の要素またはキーの `Order` インスタンスによって順序付けられます。

## Java から Flix へ

`fromJava` 関数は、Java のコレクションを Flix のコレクションに変換します：

```flix
use jvm::FromJava.fromJava
import java.util.{List => JList}
import java.util.{Set => JSet}
import java.util.{Map => JMap}

def main(): Unit \ IO =
    let l: List[String] = fromJava(JList.of("a", "b", "c"));
    let s: Set[Int32] = fromJava(JSet.of(1, 2, 3));
    let m: Map[String, Int32] = fromJava(JMap.of("a", 1, "b", 2));
    println(l);
    println(s);
    println(m)
```

このプログラムは次を出力します：

```
a :: b :: c :: Nil
Set#{1, 2, 3}
Map#{a => 1, b => 2}
```

結果の型をそれぞれ明記しているのは、それによって変換方法が選ばれるからです。`java.util.List` は `List`、`Chain`、`Vector` のいずれにも変換できます。

この関数は、Java のコレクションから新しい Flix のコレクションを構築します。そのため、少なくとも線形時間がかかります。Java のコレクションは変更される可能性があるため、`IO` エフェクトを持ちます。なお、Flix の `Set` や `Map` は、その要素またはキーの `Order` インスタンスを使用します。これは Java が使用する順序と同じであるとは限りません。

> **注意:** どちらの関数も、変換するのは 1 層分だけです。例えば、`toJava` は `List[List[Int32]]` を、Flix のリストを要素とする Java のリストに変換します。

<!--
# Java Collections

The [JVM package](./jvm-package.md) converts between Flix collections and Java
collections with its `toJava` and `fromJava` functions.

## Flix to Java

The `toJava` function converts a Flix collection to a Java collection:

```flix
use jvm::ToJava.toJava

def main(): Unit \ IO =
    let l = toJava(List#{"a", "b", "c"});     // java.util.List[String]
    let s = toJava(Set#{1, 2, 3});            // java.util.Set[Int32]
    let m = toJava(Map#{"a" => 1, "b" => 2}); // java.util.Map[String, Int32]
    println(l.get(0));
    println(s.contains(2));
    println(m.get("b"))
```

The function constructs a new Java collection and copies the elements into it.
Hence it takes at least linear time and has the `IO` effect. The result is a
normal Java collection (which can be modified).

A Flix `Set` becomes a `TreeSet` and a Flix `Map` becomes a `TreeMap`. Both are
ordered by the `Order` instance of the Flix elements or keys.

## Java to Flix

The `fromJava` function converts a Java collection to a Flix collection:

```flix
use jvm::FromJava.fromJava
import java.util.{List => JList}
import java.util.{Set => JSet}
import java.util.{Map => JMap}

def main(): Unit \ IO =
    let l: List[String] = fromJava(JList.of("a", "b", "c"));
    let s: Set[Int32] = fromJava(JSet.of(1, 2, 3));
    let m: Map[String, Int32] = fromJava(JMap.of("a", 1, "b", 2));
    println(l);
    println(s);
    println(m)
```

The program prints:

```
a :: b :: c :: Nil
Set#{1, 2, 3}
Map#{a => 1, b => 2}
```

We write the type of each result, because it selects the conversion: a
`java.util.List` can become a `List`, a `Chain`, or a `Vector`.

The function constructs a new Flix collection from the Java collection. Hence it
takes at least linear time. It has the `IO` effect, because a Java collection can
change. Note that a Flix `Set` or `Map` uses the `Order` instance of its elements
or keys. This may not be the same ordering as used by Java.

> **Note:** Both functions convert one layer. For example, `toJava` turns a
> `List[List[Int32]]` into a Java list of Flix lists.
-->
