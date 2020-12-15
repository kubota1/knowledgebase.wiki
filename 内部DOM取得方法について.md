内部DOM取得方法は下記になります。

### ■例:ページに対して#ABCページが埋め込まれ、中に#DEF要素がある例
```JavaScript
document.getElementById('ABC').contentWindow.document.getElementById('DEF');
```