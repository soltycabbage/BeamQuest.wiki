## cocos2dでなにができるのか知りたい
ここのデモページでひと通り確認できる。

http://www.cocos2d-x.org/html5-samples/samples/tests/index.html

サンプルの中で「この実装どうなってるんだろう？」って思ったらここで実装を確認できる。

https://github.com/cocos2d/cocos2d-js-tests/tree/master/tests

APIリファレンスはこちら

http://www.cocos2d-x.org/reference/html5-js/V2.2.1/index.html
## ファイル構成
### /public/cocos2d.js
一番最初に呼ばれる。

cocos2dの全般設定を行っている。

新しくjsファイルを追加した時は、ここのappFiles: [] の部分に読み込ませたいファイル名を追記する。

```javascript
    var c = {
        COCOS2D_DEBUG:2, //0 to turn debug off, 1 for basic debug, and 2 for full debug
        box2d:false,
        chipmunk:false,
        showFPS:true,
        frameRate:60,
        loadExtension:false,
        renderMode:0,
        tag:'gameCanvas', // index.html の<canvas id ="gameCanvas">に対応する
        engineDir:'js/lib/cocos2d/cocos2d/',
        appFiles:[
            'js/lib/jquery-min.js',
            'js/lib/underscore-min.js',
            'js/src/resource.js',
            'js/src/config.js',
            'js/src/chat.js',
            'js/src/inputHandler.js',
            'js/src/entity/entity.js',
            'js/src/player.js',
            'js/src/beamQuest.js'//add your own files in order here
        ]
    };
```
### /public/main.js
シーンの読み込みを行う。いまのとこ特に触る必要はなし。

### /public/js/src/resource.js

画像ファイル、マップファイルなどのスタティックファイルを読み込ませたい場合はここに書く。

ここに書いとくとcocos2dが事前に読み込んでくれるのでゲーム中にモッサリならなくて済む。


### /public/js/src/*
ここに自分たちのコードを置いていく。

追加する度にcocos2d.jsにパスを追加するのを忘れずに。

## クラスの作り方
cocos2dは継承をサポートしている。

例えばcc.Spriteを継承した独自のクラスを作りたい場合はこう書く。

```javascript
var Entity = cc.Sprite.extend({
    name: 'entity', // this.nameでアクセス可能。
    ctor: function(fileName, rect) { // コンストラクタ
        this._super(); // cc.Spriteのコンストラクタを呼び出す
    }
});
```

これを継承したPlayerクラスを作りたい場合は

```javascript
var Player = Entity.extend({...});
```

って感じで書く。


cc っていうのは（たぶんcocosの略）cocos2dが用意してるオブジェクトで、

基本的にcocos2dのクラス/メソッドはcc.を付けて呼び出す。


## 毎フレームごとに処理をさせたい
enchant.jsでいうenterFrameをcocos2dでやるにはこう書く。
```javascript
ctor: function() {
    this.scheduleUpdate(); // 毎フレーム実行させたいですって上の誰かに宣言する。
},

update: function() {
    // 毎フレーム実行させたい処理を書く
}
```