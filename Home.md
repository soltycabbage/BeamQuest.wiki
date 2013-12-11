### コーディング規約

命名規則: ClassName, methodName, variableName, CONSTANT

インデント: 半角スペース4個

use strict つける

private変数、メソッドには_をつける。

```
/**
 * @private
 */
function hoge_() {
    / ** @private */
    this.fuga_ = 0;
}
```