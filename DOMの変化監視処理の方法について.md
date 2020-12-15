特定のDOM変化を監視し、実施したい処理がある場合、<br>
setInterval関数で実行可能となる。<br>

setInterval関数を止める場合、実行時のIntervalID取得し止める。<br>

### 例:setIntervalのコード

```JavaScript
var flg = false; // 表示フラグ

var A = function(){
    var progress = document.getElementById('ABC');
    if(progress === null){
        flg = true; // 検知
    }
}

 

// インターバルID取得
var id = setInterval(function(){
    A();
    if(flg){
        // ★★検知後実施したい処理★★
        // ★★検知後実施したい処理★★
        clearInterval(id); // setInterval関数削除
    }
}, 1000);
```