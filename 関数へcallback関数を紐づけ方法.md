dialog関数起動時に、callbackFunc関数を紐づける処理を記載する。<br>

関数が紐づいているため、<br>
dialog関数のイベント等にcallbackFunc関数紐づければ都度呼び出せるようになる。<br>
※TestB関数実行時は、callbackFunc関数は実行されず、callbackFunc変数へ関数情報が代入される。<br>

### ■例:コールバック関数紐づけ
```JavaScript
function TestB(rowId, colId, callback) {
	switch (cmdID) {
	    case "new":
			var callbackFunc = function (res) {
					var a = 1;
					testB(); 
				    }
			    
			    });
			};

			TestB(undefined, 1, callbackFunc);
	break;
	    case "delete":
			var a = 2;
	break;
	    case "refresh":
			var a = 3;
	}
}

function TestB(rowId, colId, callback) {
	var params = {
		row: rowId,
		col: colId,
	};
	
	params.callback = callback;
	
	dialog.show('SearchDialog', 1, params);
}
```