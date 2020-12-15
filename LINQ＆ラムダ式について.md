ロジックを複雑に記述するより、LINQ＆ラムダ式で簡潔に記述可能。

### ■for文無し例　　3以上の数値取得 
```C#
int[] num = { 1, 2, 3, 4, 5 }; 
var res1 = num.Where(n => n >= 3); 
```

### ■2重for文無し例　重複値取得 
```C#
int[] num1 = { 1, 2, 3, 4, 5 }; 
int[] num2 = { 9, 8, 3, 4, 5 }; 
var res2 = num1.SelectMany(k => num2.Where(l => l.Equals(k))); 
```