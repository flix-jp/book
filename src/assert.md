# Assert

> 💡 **お知らせ**: このドキュメントはAIによって翻訳されています。表現に違和感がある場合は、[原文（英語）](https://doc.flix.dev/assert.html)を参照するか、[翻訳にご協力](https://github.com/flix-jp/book/edit/master/src/assert.md)ください。

Flix は、実行時のアサーション(Assertion)のためのライブラリエフェクトとして `Assert` を提供しています。`Assert` エフェクトにはデフォルトハンドラがあるため、`main` で明示的に `runWithIO` を呼び出す必要はありません。

## 基本的なアサーション

`Assert` モジュールは、いくつかのアサーション関数を提供しています。

```flix
mod Assert {
    /// `cond` が `true` であることをアサートします。
    def assertTrue(cond: Bool): Unit \ Assert

    /// `cond` が `false` であることをアサートします。
    def assertFalse(cond: Bool): Unit \ Assert

    /// `expected` が `actual` と等しいことをアサートします。
    def assertEq(expected: {expected = a}, actual: a): Unit \ Assert with Eq[a], ToString[a]

    /// `unexpected` が `actual` と等しくないことをアサートします。
    def assertNeq(unexpected: {unexpected = a}, actual: a): Unit \ Assert with Eq[a], ToString[a]

    /// `o` が `Some` であることをアサートします。
    def assertSome(o: Option[a]): Unit \ Assert

    /// `o` が `None` であることをアサートします。
    def assertNone(o: Option[a]): Unit \ Assert

    /// `r` が `Ok` であることをアサートします。
    def assertOk(r: Result[e, a]): Unit \ Assert

    /// `r` が `Err` であることをアサートします。
    def assertErr(r: Result[e, a]): Unit \ Assert

    /// `ma` が空であることをアサートします。
    def assertEmpty(ma: m[a]): Unit \ { Assert, Foldable.Aef[m] }
        with Foldable[m], ToString[m[a]]

    /// `ma` が空でないことをアサートします。
    def assertNonEmpty(ma: m[a]): Unit \ { Assert, Foldable.Aef[m] }
        with Foldable[m], ToString[m[a]]

    /// 指定されたメッセージ `msg` とともに無条件に成功します。
    def success(msg: String): Unit \ Assert

    /// 指定されたメッセージ `msg` とともに無条件に失敗します。
    def fail(msg: String): Unit \ Assert
}
```

## デフォルトハンドラで `Assert` を使う

デフォルトハンドラは失敗時に `AssertionError` をスローするため、明示的なハンドラは必要ありません。

```flix
use Assert.{assertTrue, assertFalse, assertEq, assertNeq}

def main(): Unit \ { Assert, IO } =
    assertTrue(1 + 1 == 2);
    assertFalse(1 > 2);
    assertEq(expected = 4, 2 + 2);
    assertNeq(unexpected = 0, 1 + 1);
    println("All assertions passed!")
```

## 失敗を標準出力に表示する

`runWithStdOut` ハンドラは、アサーションの失敗を標準出力に表示しつつ、実行を継続させます。

```flix
use Assert.assertEq

def main(): Unit \ IO =
    run {
        assertEq(expected = 4, 2 + 2);
        assertEq(expected = 10, 3 + 3);
        println("Execution continued after failing assertion.")
    } with Assert.runWithStdOut
```

## Logger で失敗をログに記録する

`runWithLogger` ハンドラは、アサーションの失敗を `Logger` エフェクトに送ります。

```flix
use Assert.assertEq

def main(): Unit \ IO =
    run {
        assertEq(expected = 42, 21 + 21);
        assertEq(expected = 10, 3 + 3);
        println("Execution continued after failing assertion.")
    } with Assert.runWithLogger
      with Logger.runWithIO
```

<!--
# Assert

Flix provides `Assert` as a library effect for runtime assertions. The `Assert`
effect has a default handler, so no explicit `runWithIO` call is needed in
`main`.

## Basic Assertions

The `Assert` module provides several assertion functions:

```flix
mod Assert {
    /// Asserts that `cond` is `true`.
    def assertTrue(cond: Bool): Unit \ Assert

    /// Asserts that `cond` is `false`.
    def assertFalse(cond: Bool): Unit \ Assert

    /// Asserts that `expected` equals `actual`.
    def assertEq(expected: {expected = a}, actual: a): Unit \ Assert with Eq[a], ToString[a]

    /// Asserts that `unexpected` does not equal `actual`.
    def assertNeq(unexpected: {unexpected = a}, actual: a): Unit \ Assert with Eq[a], ToString[a]

    /// Asserts that `o` is `Some`.
    def assertSome(o: Option[a]): Unit \ Assert

    /// Asserts that `o` is `None`.
    def assertNone(o: Option[a]): Unit \ Assert

    /// Asserts that `r` is `Ok`.
    def assertOk(r: Result[e, a]): Unit \ Assert

    /// Asserts that `r` is `Err`.
    def assertErr(r: Result[e, a]): Unit \ Assert

    /// Asserts that `ma` is empty.
    def assertEmpty(ma: m[a]): Unit \ { Assert, Foldable.Aef[m] }
        with Foldable[m], ToString[m[a]]

    /// Asserts that `ma` is non-empty.
    def assertNonEmpty(ma: m[a]): Unit \ { Assert, Foldable.Aef[m] }
        with Foldable[m], ToString[m[a]]

    /// Unconditionally succeeds with the given message `msg`.
    def success(msg: String): Unit \ Assert

    /// Unconditionally fails with the given message `msg`.
    def fail(msg: String): Unit \ Assert
}
```

## Using `Assert` with the Default Handler

The default handler throws an `AssertionError` on failure, so no explicit
handler is needed:

```flix
use Assert.{assertTrue, assertFalse, assertEq, assertNeq}

def main(): Unit \ { Assert, IO } =
    assertTrue(1 + 1 == 2);
    assertFalse(1 > 2);
    assertEq(expected = 4, 2 + 2);
    assertNeq(unexpected = 0, 1 + 1);
    println("All assertions passed!")
```

## Printing Failures to Standard Out

The `runWithStdOut` handler prints assertion failures to standard out but allows
execution to continue:

```flix
use Assert.assertEq

def main(): Unit \ IO =
    run {
        assertEq(expected = 4, 2 + 2);
        assertEq(expected = 10, 3 + 3);
        println("Execution continued after failing assertion.")
    } with Assert.runWithStdOut
```

## Logging Failures with the Logger

The `runWithLogger` handler sends assertion failures to the `Logger` effect:

```flix
use Assert.assertEq

def main(): Unit \ IO =
    run {
        assertEq(expected = 42, 21 + 21);
        assertEq(expected = 10, 3 + 3);
        println("Execution continued after failing assertion.")
    } with Assert.runWithLogger
      with Logger.runWithIO
```
-->
