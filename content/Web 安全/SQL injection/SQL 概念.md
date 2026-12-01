---
title: SQL 概念
date: 2026-12-01
updated: 2026-12-01
tags:
  - SQL概念
description: SQL 概念
---
## 什么是 Structured Query Language（SQL）？

SQL 查询（也称为 SQL 命令或 SQL 语句）使用户能够轻松地在关系数据库（或 SQL 数据库）中添加、检索、更新、删除和汇总数据，并以其他方式管理数据。在这些关系数据库中，结构化数据会按行和列排列，共同构成表。数据通常分布在多个相关表中，并可通过主键或外键建立关联。

SQL 是一种声明式语言，这意味着它描述的是用户希望计算机做什么，而不是如何实现。例如，用户编写 SQL 查询来获取数据时，无需列出数据库应采取哪些步骤来收集这些数据；只需描述结果应该是什么样子：

```sql
SELECT name, email
FROM customers
WHERE city = 'New York';
```

SQL 是现代技术栈中的基础且用途广泛的工具，以其数据操作能力、快速查询处理和强大的安全功能而著称。它还具有跨不同系统的兼容性、满足不断增长的数据需求的可扩展性，以及完善的开源生态和社区支持。

## SQL 查询如何运作？

关系型数据库以表格形式（行和列）组织数据，并支持不同表之间建立关联。例如，客户服务数据库可能会分别使用不同的表来存储客户信息、购买记录、产品代码和联系方式，并通过唯一的客户 ID 等键将这些表关联起来。

SQL 允许用户编写查询（和子查询）来操作这些数据。在 SQL 处理过程中，这些命令会经过多个软件组件：

首先，**解析器**会验证 SQL 语句是否正确，并将其转换为数据库能够理解的格式（例如标记化符号）。此步骤涉及语法分析和语义检查。解析器还会验证用户是否有权执行该操作。

随后，**关系引擎**（也称为**查询优化器**）会规划最高效的数据检索、修改或添加策略。它通过评估不同的查询执行计划来实现这一点。它会以字节码（一种虚拟机语言）的形式编写计划。此步骤对于优化数据库性能和资源使用至关重要。

最后，**存储引擎**会处理字节码、运行 SQL 语句并管理物理数据存储。它负责处理数据的物理表示，包括文件格式和数据缓冲。它还会将结果返回给用户或应用程序。此步骤有助于确保高效地访问和更新磁盘上的数据。这种关联通常涉及一对多或多对多等关系，并使用主键和外键来建立，以帮助确保数据完整性。

## 最常见的 SQL 查询

SQL 数据库支持各种用于数据操作的 SQL 查询。不过，不同数据库的 SQL 查询可能有所不同，因为它们可能使用各自的 SQL 语法。

基本的 SQL 查询包括：

### SELECT

从一个或多个表中检索数据：

```sql
SELECT name, email
FROM customers
WHERE city = 'New York';
```

此语句从 customers 表中检索所有居住在纽约的客户的姓名和电子邮件。

### INSERT

向表中添加新行：

```sql
INSERT INTO customers (name, email, city)
VALUES ('Jane Doe', 'jane.doe@example.com', 'Los Angeles') ;
```

此语句向 customers 表中添加一条新记录：

- 姓名：Jane Doe
- 电子邮箱：`jane.doe@example.com`
- 城市：Los Angeles

### UPDATE

修改表中的现有数据：

```sql
UPDATE customers
SET email = 'new.email@example.com'
WHERE name = 'John Doe' ;
```

此语句将 customers 表中名为“John Doe”的客户的电子邮箱更新为“`new.email@example.com`”。

### DELETE

根据条件从表中删除行：

```sql
DELETE FROM customers
WHERE city = 'Boston' ;
```

此语句会删除 customers 表中所有城市为“Boston”的记录。

### CREATE TABLE

定义一个新表及其结构：

```sql
CREATE TABLE products (
product_id INT PRIMARY KEY,
name VARCHAR(100),
price DECIMAL(10, 2)
) ;
```

此语句会创建一个名为 products 的新表，包含三列：

- `product_id`（整数类型的主键）
- `name`（最长 100 个字符的可变长度字符串）
- `price`（总共 10 位数字、小数点后 2 位的十进制数）

### ALTER TABLE

修改现有表的结构：

```sql
ALTER TABLE customers
ADD COLUMN birthday DATE ;
```

此语句在现有的 customers 表中新增一个 DATE 类型的 birthday 列。

### DROP TABLE

删除表及其所有数据：

```
DROP TABLE old_customers ;
```

此语句会删除 `old_customers` 表及其所有数据。

### JOIN

将两表或者多表中的列放在一个结果集中。当然，这并不是无脑合并，需要依据列与列之间的关系。

```sql
SELECT c.name, p.name AS product_name
FROM customers c
JOIN orders o ON c.customer_id = o.customer_id
JOIN products p ON o.product_id = p.product_id
WHERE c.city = 'New York' ;
```

要查询客户以及其购买过的产品信息，但 customers 表中没有产品信息（products 表中才有），于是通过 JOIN，以 order 表为媒介（因为订单信息中能看到客户与产品之间的关联），将客户与产品合并到一个结果集中，就可以输出对应的结果了。

## 参考资料

- [What Is Structured Query Language (SQL)?](https://www.ibm.com/think/topics/structured-query-language)