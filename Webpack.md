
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
### セットアップ
npmで新規プロジェクトを始め、webpackをインストールします。

```
mkdir webpack-demo
cd webpack-demo
npm init -y
npm install webpack@beta --save-dev
mkdir src
touch index.html src/app.js webpack.config.js
```

コマンドの実行で自分のプロジェクトにwebpackをインストールできます。
--save-devオプションをつけることでpackage.jsonにインストールしたモジュールをdevDependenciesに自動で追加記述してくれます。

インストール後、ファイルを以下のように編集します。
