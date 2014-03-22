# 準備
ユニットテストには以下のライブラリを用いるので ``` % npm install ``` して入れてください。
* mocha - テストフレームワーク
* [expect.js](https://github.com/LearnBoost/expect.js/) - assertion用ライブラリ
* [sinon.js](http://sinonjs.org/) - スタブ、モック生成用ライブラリ


# 書き方
テストの記法構造は以下のとおりです。
```javascript
// この3つはどのテストファイルでも必ずrequireすること。
var init = require('beamQuest/init'),
    expect = require('expect.js'),
    sinon = require('sinon');

describe('テストのタイトル', function() {
   beforeEach(function() {
      // テストケースごとに実行する前処理
   });

   afterEach(function() {
      // テストケースごとに実行する後処理
   });

   // テストケース
   it('hogeがfugaしたらmogeする', function() {
      hoge.fuga();
      expect(hoge.getMoge()).to.be('moge');
   });

   it('...', function() {...});
});
```
テストの書き方は [playerSpec.js](https://github.com/soltycabbage/BeamQuest/blob/master/app/beamQuest/ctrl/playerSpec.js) を参考にしてください。

ルールとしては以下の二点です。
* テスト対象と同じ階層にテストファイルを置く
* *Spec.jsというファイル名にする

# 実行する
bin下にスクリプトを置いてるので以下を叩くだけでOKです。
```
% ./bin/run_test.sh
```


# TIPS
## expectについて
結果のアサーションにはexpect.jsを用いています。

書き方としてはいろいろありますが、to.be()を使うことが多いです。

```javascript
expect(actual).to.be(expected); // actual === expectedなら成功
expect(actual).to.be.greaterThan(expected); // actual > expectedなら成功
expect(actual).to.be.lessThan(expected); // actual < expectedなら成功
```

その他の書き方については [expect.js documentation](https://github.com/LearnBoost/expect.js/)を参考にしてください。
## メソッドをスタブ化したい
sinonを使うことでテストに関係ないメソッドをスタブすることができます。

例えばこういうDBアクセスを伴うメソッドがある場合に、
```javascript
var Hoge = function() {};
Hoge.prototype.getValue() {
   return this.getValueFromDB()
}
Hoge.prototype.getValueFromDB = function() {
  // DBにアクセスする処理
}

```

テストでこう書くことによって、getValueFromDBの振る舞いを変えることができます。
```
it('testGetValue', function() {
   sinon.stub(Hoge, 'getValueFromDB').returns('moge'); // かならず'moge'が返る。
});
```

ビムクエだとsocket通信が入る処理が邪魔になる場合が多いので、そういうときはスタブ化するといい感じにテストを実行できると思います。