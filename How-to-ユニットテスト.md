# 準備
ユニットテストには以下のライブラリを用いるので ``` % npm install ``` して入れてください。
* mocha - テストフレームワーク
* [expect.js](https://github.com/LearnBoost/expect.js/) - assertion用ライブラリ
* [sinon.js](http://sinonjs.org/) - スタブ、モック生成用ライブラリ


# 書き方
テストの記法構造は以下のとおりです。
```javascript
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