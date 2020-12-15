getElementById関数内に、別の関数を埋め込め実施する。

下記例は、「document.fieldsTab["abc"]  = 123456abcdefspan」から「replace("span", "")」実施し、<br>
ID「123456abcdef」の要素を取得するコードである。<br>

### ■例:処理実施と同時にIDを取得するコード
```JavaScript
var elm = document.getElementById(document.fieldsTab["abc"].replace("span", ""));
```
