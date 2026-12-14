---
title: Second-order SQL injection
date: 2026-10-01
updated: 2026-10-05
tags:
  - SQL
  - 二阶
description: Second-order SQL injection
---
二阶 SQL 注入，顾名思义，通过两阶段实现 SQL 注入。

第一阶段，攻击者将 Payload 存入到目标数据库中（注册、修改 Profile 等操作都能实现）。

第二阶段，应用主动应用或者攻击者主动调用，使得应用会将存入的 Payload 应用到新的 SQL 语句中，若没有做好防护（应用往往会更信任来自内部的数据），则会造成 SQL 注入。