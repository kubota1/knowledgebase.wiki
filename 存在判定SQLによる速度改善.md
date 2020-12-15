
件数が多い時の存在判定は「EXISTS」ではなく、 
「INNER JOIN」使用することで処理速度が向上。 

■例:EXISTS文
```SQL
SELECT * 
FROM A 
WHERE EXISTS 
    ( SELECT id FROM B WHERE A.id = B_id); 
```

■例　INNER JOIN 文
```SQL
SELECT * 
FROM A 
INNER JOIN 
    ( SELECT DISTINCT B_id FROM B) AS sub 
ON sub.B_id = A.id; 
```
