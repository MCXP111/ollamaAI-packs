# SQLite 常用语句

```sql
-- 建表
CREATE TABLE IF NOT EXISTS sales(id INTEGER PRIMARY KEY, month TEXT, region TEXT, qty INTEGER, price REAL);
-- 按月汇总
SELECT month, SUM(qty) AS 销量, SUM(qty*price) AS 销售额 FROM sales GROUP BY month ORDER BY month;
-- 分组占比
SELECT region, SUM(qty)*1.0/(SELECT SUM(qty) FROM sales) AS 占比 FROM sales GROUP BY region;
-- 空值处理
SELECT COALESCE(region,'未知'), COUNT(*) FROM sales GROUP BY 1;
```

注意：一次只执行一条语句；查询默认返回前 50 行。
