---
title: Python
date: 2026-12-01
updated: 2026-12-01
tags:
  - Python
  - 官方文档
  - SQL注入
description: Python
---
## 多线程

[[Blind SQL injection|盲注场景]]，经常涉及到枚举、逐字符判断等场景，利用多线程可以提速。

资源：

- [threading 模块](https://docs.python.org/zh-cn/3.15/library/threading.html)
- [concurrent.futures 模块](https://docs.python.org/zh-cn/3.15/library/concurrent.futures.html)

## string 模块

为[[Blind SQL injection|盲注场景]]准备的字典。

资源：

- [官方文档](https://docs.python.org/zh-cn/3.15/library/string.html)

## requests 模块

用 Python 利用 SQL 注入，发起网络请求的操作必不可少。

资源：

- [requests 模块](https://requests.readthedocs.io/en/latest/user/quickstart)
- [获取响应时间（点开链接后，搜索“elapsed”）](https://docs.python-requests.org/en/latest/api/)
- [`datetime.timedelta` 对象的属性以及方法](https://docs.python.org/zh-cn/3.15/library/datetime.html#timedelta-objects)