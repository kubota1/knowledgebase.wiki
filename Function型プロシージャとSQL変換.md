Function型プロシージャをSQLへ変換する方法を記載する。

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