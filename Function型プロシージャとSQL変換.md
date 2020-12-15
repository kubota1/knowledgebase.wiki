Function型プロシージャをSQLへ変換する方法を記載する。

■手順<br>
①:CREATE句やRETURN句を全て外す。<br>
➁:一時テーブル宣言し、テーブルを返す。

### Function型プロシージャ

```
CREATE FUNCTION Test.testtable(@id CHAR(32))

RETURNS @RETTBL TABLE
(
    ID CHAR(32)
)
BEGIN
    INSERT INTO @RETTBL
    SELECT
        ID
    FROM
        innovator.USER;
    
    RETURN
END
```

### SQL
```
CREATE TABLE #RETTBL (
	ID CHAR(32)
);

SELECT
	ID
FROM
	innovator.USER;
```