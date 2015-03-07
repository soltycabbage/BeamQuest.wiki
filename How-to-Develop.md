## 初期設定

```
$ npm install -g grunt-cli bower
```

## サーバサイド typescript コンパイル

typescript で書かれたコードを node.js で動かすためにコンパイルして target/ ディレクトリに出力します。
コンパイルは `npm start` で行うようにしているので単に実行のみしたい場合は `npm start` だけで大丈夫です。

typescript からコンパイルした javascript が見たいという場合は下記コマンドを実行してビルドしてください。
やっていることは target/ ディレクトリを出力先として、ts ファイルから js へのコンパイルおよび js ファイルのコピーです。

```
$ grunt build
```

# ライブラリメンテナンス

## サーバサイド js ライブラリ更新方法

インストールについては適宜必要な物をインストールしてください。

アップデートについては下記コマンドで最新でないバージョンを確認することが出来ます。

```
$ npm outdated
```

最新でない場合は node.js なので package.json を更新して update などをおこなってください。

david というツールを使うと outdated なライブラリを一気に更新することが出来ます。

```
$ npm install -g david
$ david update
```

## クライアントサイド js ライブラリ更新方法

bower.json のバージョンを新しいものに変えて `bower update` して追加されたファイルごとコミットしてください．

例

```diff
diff --git a/bower.json b/bower.json
index fb02766..500cfcc 100644
--- a/bower.json
+++ b/bower.json
@@ -2,7 +2,7 @@
   "name": "MyApplication",
   "dependencies": {
     "cocos2d-html5": "Cocos2d-html5-v2.2.2",
-    "underscore": "1.5.2",
+    "underscore": "1.6.0",
     "jquery": "1.11.0-beta2",
     "jquery-ui": "1.10.4"
   }
diff --g
```

```
$ bower update
bower cocos2d-html5#Cocos2d-html5-v2.2.2           cached git://github.com/cocos2d/cocos2d-html5.git#Cocos2d-html5-v2.2.2
bower cocos2d-html5#Cocos2d-html5-v2.2.2         validate Cocos2d-html5-v2.2.2 against git://github.com/cocos2d/cocos2d-html5.git#Cocos2d-html5-v2.2.2
bower jquery-ui#1.10.4                             cached git://github.com/components/jqueryui.git#1.10.4
bower jquery-ui#1.10.4                           validate 1.10.4 against git://github.com/components/jqueryui.git#1.10.4
bower jquery#1.11.0-beta2                          cached git://github.com/jquery/jquery.git#1.11.0-beta2
bower jquery#1.11.0-beta2                        validate 1.11.0-beta2 against git://github.com/jquery/jquery.git#1.11.0-beta2
bower underscore#1.6.0                             cached git://github.com/jashkenas/underscore.git#1.6.0
bower underscore#1.6.0                           validate 1.6.0 against git://github.com/jashkenas/underscore.git#1.6.0
bower jquery#>=1.6                                 cached git://github.com/jquery/jquery.git#2.1.1
bower jquery#>=1.6                               validate 2.1.1 against git://github.com/jquery/jquery.git#>=1.6
bower sizzle#1.10.12                               cached git://github.com/jquery/sizzle.git#1.10.12
bower sizzle#1.10.12                             validate 1.10.12 against git://github.com/jquery/sizzle.git#1.10.12
bower underscore#1.6.0                            install underscore#1.6.0

underscore#1.6.0 public/lib/underscore
$ git add -A bower.json public/lib/underscore/
（省略）
$ git commit
```

## ユニットテスト

[[How to ユニットテスト|How to ユニットテスト]] のページを参照

とりあえず実行方法

```
$ npm test
```

## 開発ツール

spy-js いいよ http://qiita.com/nise_nabe/items/91003e1d45dba2009648

こんな設定にするとよさげ．（設定の画像）
https://gist.github.com/nise-nabe/aad5e236e70a3769c90a

## コーディング規約

命名規則: ClassName, methodName, variableName, CONSTANT

インデント: 半角スペース4個

private変数、メソッドにはサフィックスに _ をつける。

JSDoc の記述は[Closure Compiler](https://developers.google.com/closure/compiler/docs/js-for-compiler)に従う
また，型情報は {} で囲む．

```js
/**
 * @private
 */
function hoge_() {
    / ** @private */
    this.fuga_ = 0;
}
/**
 * @extends {cc.Class}
 */
bq.SomeClass = cc.Class.extends({
});
```