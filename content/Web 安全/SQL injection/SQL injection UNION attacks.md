---
title: SQL injection UNION attacks
date: 2026-12-01
updated: 2026-12-01
tags:
  - 联合注入
  - SQL注入
description: SQL injection UNION attacks
---
当应用程序容易受到 SQL 注入攻击，且查询结果会显示在应用程序的响应中时，你可以使用 `UNION` 关键字从数据库中的其他表检索数据。这通常称为 SQL injection UNION attacks（国内常说“联合注入攻击”）。

`UNION` 关键字使你能够执行一个或多个额外的 `SELECT` 查询，并将结果追加到原始查询中。例如：

```sql
SELECT a, b FROM table1 UNION SELECT c, d FROM table2
```

此 SQL 查询会返回一个包含两列的结果集，其中包含 `table1` 中的 `a` 列和 `b` 列，以及 `table2` 中的 `c` 列和 `d` 列的值。

要使 `UNION` 查询正常工作，必须满足两个关键要求：

- 各个查询必须返回相同数量的列
- 各个查询中每列的数据类型必须兼容

因此，要想实现 SQL injection UNION attacks，通常需要确定：

- 原始查询返回多少列
- 原始查询返回的列中，哪些列的数据类型适合存放注入查询的结果
- 原始查询返回的列中，哪些列会回显在结果中

## 确定所需的列数

有两种有效方法可以确定原始查询返回的列数。

### ORDER BY 子句

一种方法是注入一系列 `ORDER BY` 子句，并逐步增加指定的列索引，直到出现错误。例如，如果注入点位于原始查询 `WHERE` 子句中的带引号字符串内，则可以提交：

- `' ORDER BY 1--`
- `' ORDER BY 2--`
- `' ORDER BY 3--`
- ……

这一系列有效载荷会修改原始查询，按结果集中的不同列对结果进行排序。 `ORDER BY` 子句中的列可以通过索引指定，因此无需知道任何列名。当指定的列索引超出结果集中的实际列数时，数据库会返回错误，例如：

```
The ORDER BY position number 3 is out of range of the number of items in the select list.
```

应用程序可能会在 HTTP 响应中直接返回数据库错误，但也可能返回通用错误响应。还有些情况下，它可能根本不返回任何结果。但无论是哪种情况，只要能够检测到响应中的某些差异，就可以推断查询返回的列数。

### NULL

第二种方法是提交一系列 `UNION SELECT` 有效载荷，其中指定不同数量的 null 值：

- `' UNION SELECT NULL--`
- `' UNION SELECT NULL, NULL--`
- `' UNION SELECT NULL, NULL, NULL--`

如果 null 值的数量与列数不匹配，数据库就会返回错误，例如：

```
All queries combined using a UNION, INTERSECT or EXCEPT operator must have an equal number of expressions in their target lists.
```

之所以用 `NULL` 去进行占位，是因为原始查询与注入查询中各列的数据类型必须兼容。而 `NULL` 可以转换为所有常见数据类型，因此当列数正确时，它能最大限度地提高有效载荷执行成功的可能性。

与[[#ORDER BY 子句|上一种方法]]一致，应用程序可能会在 HTTP 响应中直接返回数据库错误，但也可能返回通用错误，或者不返回任何结果。当 null 值的数量与列数匹配时，数据库会在结果集中返回一条额外的记录，其中每列的值都是 null。如果幸运的话，你会在响应中看到一些额外内容，例如 HTML 表格中的额外一行。否则，null 值可能会触发其他错误，例如 `NullPointerException`。在最糟糕的情况下，响应看起来可能与 null 值数量不正确时的响应相同，这会导致该方法失效。

Oracle 数据库比较特殊，它规定每个 `SELECT` 查询都必须使用 `FROM` 关键字，并指定一个有效的表。换言之，用 `NULL` 猜测列数的方式，在 Oracle 数据库中还得额外知晓一个有效表。

不过，我们可以采用 Oracle 内置的 `dual` 表来实现“列猜测”的目的：

```
' UNION SELECT NULL FROM DUAL--
```

## 查找具有有用数据类型的列

数据类型匹配是 UNION 有效的前提之一，而我们要获取的数据通常是字符串类型，这意味着确定完列数之后，需要探测哪一列属于字符串类型。 

这同样可以通过枚举的方式去探测，比如：

- `' UNION SELECT 'a',NULL,NULL,NULL--`
- `' UNION SELECT NULL,'a',NULL,NULL--`
- ……

如果列的数据类型与字符串数据不兼容，注入的查询就会导致数据库错误，例如：

```
Conversion failed when converting the varchar value 'a' to data type int.
```

如果没有发生错误，并且应用程序的响应中包含一些额外内容，其中包括注入的字符串值，那么相关列就适合用于检索字符串数据。

## 在单个列中提取多个值

在部分情况中，可能只有单列符合要求或者只返回一列。那如果要返回多列的信息该怎么办呢？

你可以将多个列的值拼接在一起，这样仅通过一列就可以显示多列的结果。而且你还可以在拼接的时候使用无关字符来清楚地分隔结果。

例如，在 Oracle 上，你可以提交以下输入：

```sql
' UNION SELECT username || '~' || password FROM users--
```

`||` 在 Oracle 中用于拼接字符串，因此结果大致是：

```
...
administrator~s3cure
wiener~peter
carlos~montoya
...
```