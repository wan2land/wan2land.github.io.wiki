## 슬로우 쿼리

슬로우 쿼리시 반드시 필요한 SQL 구문입니다. (급할 때)

```sql
SELECT * FROM information_schema.processlist order by `TIME`; -- show processlist 와 동일함
```

`show processlist`를 통해 조회를 하게 되면, 원하는 조건을 걸 수가 없기 때문에 `information_schema`를 이용하여 조회합니다.

그리고 해당 쿼리가 있으면 다음 식을 통해서 죽일 수 있습니다.

```sql
kill 12345;
```

보통은 잘못된 인덱스 설계때문에 발생합니다.
