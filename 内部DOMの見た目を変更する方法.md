内部DOMへ直接アクセスせず、内部DOMの見た目を変更する方法。

### ■例:内部DOMのスタイル表示非表示にするコード例
```JavaScript
document.getElementsByName("mainDisplay")[0]
            .getElementsByTagName("iframe")[0].style.display="";

document.getElementsByName("mainDisplay")[0]
            .getElementsByTagName("iframe")[0].style.display="none";
```