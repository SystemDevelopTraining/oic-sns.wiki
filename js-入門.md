# jsが動く環境について

jsが動くのはブラウザ上だけではない。

jsが動く環境は以下の通りである。

* ブラウザ
* Node.js

Node.jsとは主にサーバ側で動作させるための、JS動作環境である。

# 変数宣言

**変数宣言**には`var`,`let`,`const`の三種類がある。
このうち、`var`はクソなので覚える必要はない。

## let

`let`は一般的な変数宣言に使う。

```js
let a = 123;
let b = "hoge";
b=777;
console.log(a);
console.log(b);
```
このように`let 変数名=値`で変数宣言ができ、`変数名=値`で**再代入**できる。

## const

`const`は**再代入**ができない変数宣言に使う。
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

以下の例は、bの値は変更はされていものの、**再代入**されていないので合法である。
```js
const b=[1,2,3];
b.push(4);
console.log(b);
```