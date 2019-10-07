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

**値**の種類には`number`、`boolean`、`string`、`function`、`object`、`undefined`などがある。

## number
`number`は`倍精度 64 bit バイナリ形式 IEEE 754 `。
簡単に言えば`number`は**浮動小数点数**というわけだ。

**C言語**などと違って、**整数**と**実数**で**値**の種類が分けられているわけではないことに注意しよう。

例
```js
4444;
3.14;
4+5;
8/3;
```

## boolean

真理値を表す値。`true`、`false`どちらかの値をとる。
主に`if`や、`for`,`while`などの条件分岐に利用する値として利用する。

例
```js
true;
false;
4===7; // false
!0; // 0はnumberだが、!演算子により、falseに変換され、trueに反転した値になる。
```
## string

`string`は**文字列**を表す**値**である。

例
```js
"aaabbbccc";
"pp"+"ap"; // "ppap"
String(1+5); // "6"
```

## function

`function`は一般に**関数**と呼ばれるものの性質(trait)を持つ。
**関数**とは、何か**値**を渡すと、なんらかの処理が実行され結果を**値**として返すものである。

(当たり前だが、数学での厳密な関数という文脈での説明はしない)

構文を具体例を使って説明していく。

### 名前付き関数
まずは、名前付き**関数**からだ。

```js
//受け取った値に+5した値を返す関数
function plusFive(abc){
   return abc+5;
}

plusFive(75); // 80

//関数は値なので当然変数に代入できる
const f=plusFive;
f(10); // 15
```

### ラムダ式

**ラムダ式**は、名前付き**関数**と比べ、`function`という文字と、**関数**の名前が省略された**関数**と考えてよい。

```js
//受け取った値に+5した値を返す関数を変数fに代入
const f= (abc)=>{
   return abc+5;
}

f(10); // 15
```

```js
//ラムダ式の引数が一つならば、()を省略できる
const f= abc=>{
   return abc+5;
}
```

```js
//ラムダ式の本体の式が一つならば、{}を省略できる
const f= abc=>abc+5;
```


### 無名関数

**ラムダ式**との文法上の違いは、`function`、`()`、`{}`が省略できないという点である。

**ラムダ式**との意味上の違いは`this`のスコープが違うという点であり、詳しくは説明しないが、非直観的な動作をする。
なので、**ラムダ式**できるだけ使用していただきたい。

```js
const f = function(abc){return abc+5};
```

## object

**object**とはキーと値の組を複数持つデータ構造のことである。

### オブジェクト初期化子

## undefined

# プリミティブ値とオブジェクト値の違い
 * プリミティブ値
   * number
   * boolean
   * string
   * null
   * undefined
 * オブジェクト値
   * object
   * function

# 変換ルール

# 比較

# クラス

# モジュール分割

# 分割代入

# 非同期