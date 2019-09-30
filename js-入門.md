# jsが動く環境について

jsが動くのはブラウザ上だけではない。

jsが動く環境は以下の通りである。

* ブラウザ
* Node.js

Node.jsとは主にサーバ側で動作させるための、JS動作環境である。

# 変数宣言

**変数宣言**(variable declaration)には`var`,`let`,`const`の三種類がある。
このうち、`var`はクソなので覚える必要はない。

## let

`let`は一般的な**変数宣言**に使う。

```js
let a = 123;
let b = "hoge";
b=777;
console.log(a);
console.log(b);
```
このように`let 変数名=値`で**変数宣言**ができ、`変数名=値`で**再代入**できる。

## const

`const`は**再代入**ができない**変数宣言**に使う。
コードを見やすくするためにも**できるだけ`const`を使うことを推奨する**。

```js
const a=7788;
console.log(a);
```

以下の例は違法である。
```js
const a=777;
a=999;
// Uncaught TypeError: Assignment to constant variable.
```

以下の例は、bの**変数**の**値**は変更はされていものの、**再代入**されていないので合法である。
このように、jsの`const`の**変数**は**不変**(immutable)ではないことに気を付けてほしい。

```js
const b=[1,2,3];
b.push(4);
console.log(b);
```

# 値

**値**(value)とは、**式**(expression)が**評価**(evaluate)されて得られる最終的な結果のことである。

**値**の種類には`number`、`boolean`、`string`、`object`、`undefined`などがある。

## number
numberは倍精度 64 bit バイナリ形式 IEEE 754 

## boolean

## string

## object

## undefined
