
## はじめに
はじめまして、トアンです。

最近、webpackというものが流行っているとのことで自分も使ってみました。

webpackの概要と基本的な使い方を個人的に紹介したいと思います。

## Webpackとは
* Webpackとは、複数のファイルを１つにまとめてくれるものです。
* 最も多い使用の仕方は、JavaScriptファイルをバンドルすることですが、他にもcssや画像ファイルなどもまとめることができます。
* まとめることでウェブページのHTTPリクエストの数を減らしたり、高度なウェブアプリケーションの開発に役立ちます。

![webpack](https://ics.media/wp-content/uploads/2016/05/160519_webpack_is.png)

## 使い方
### インストール
以下のコマンドを実行してください。

`npm install webpack -g`

### デモプロジェクトの作成

```
mkdir webpack-demo
cd webpack-demo
mkdir src
touch index.html src/index.js src/greeter.js webpack.config.js
```

インストール後、ファイルを以下のように編集します。

* greeter.js

```
function greet() {
    console.log('Have a great day!');
};

export default greet;
```

* index.js

```
import greet from './greeter.js';

console.log("I'm the entry point");
greet();
```

* index.html

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>
</head>
<body>
    <script type="text/javascript" src="./dist/bundle.js"></script>
</body>
</html>
```

* webpack.config.js
```
var path = require('path');

module.exports = {
  entry: './src/index.js',
  output: {
    filename: 'bundle.js',
    path: path.resolve(__dirname, 'dist')
  }
};
```

このファイルはwebpackのconfigのファイルです。
* entryとは他のjsファイルを参照しているmainのjsファイルを記述します。require文やimport文が記述されているファイルをここに書きます。
* outputはjsファイルを一つにまとめて出力するファイルについて記述します。今回は/dist/bundle.jsがwebpackコマンドを実行することによってできます。

### 実施

`webpack`というコマンドを実行して、ブラウザでHTMLファイルを開いて、以下の結果となります。

![結果](https://tutorialzine.com/media/2017/04/console-greet.png)

index.js(エントリーポイント)とgreeterモジュールはbundle.jsという1つのファイルにコンパイルされ、ブラウザによって実行されました。 

これまでに起こったことの簡単なフローチャートは以下となります。

![Flowchart](https://tutorialzine.com/media/2017/04/webpack-flow-1.png)

## 最後に

なんとなくwebpackについて理解して頂けたでしょうか？

もっと知りたい方は以下の参考リンクに進んでみてください。

[Webpackってどんなもの？](http://qiita.com/kmszk/items/45fb4690ace32216ca25)

[最新版で学ぶwebpack 3入門 – JavaScript開発で人気のバンドルツール](https://ics.media/entry/12140)
