---
title: "WITHOUT"
url: "https://ydb.tech/docs/ru/yql/reference/syntax/select/without?version=v26.1"
doc_path: "ru/yql/reference/syntax/select/without"
version: "v26.1"
lang: "ru"
source_path: "ru/core/yql/reference/syntax/select/without.md"
vcs_url: "https://github.com/ydb-platform/ydb/tree/main/ydb/docs/ru/core/yql/reference/syntax/select/without.md"
description: "Исключение столбцов из результата запроса SELECT *. С модификатором IF EXISTS не выдается ошибки для отсутствующих столбцов. Примеры."
revision: "14471ed9e0a2a78da0fdfa2e326f2dd2974d5aff"
---

# WITHOUT

Исключение столбцов из результата запроса `SELECT *`. С модификатором `IF EXISTS` не выдается ошибки для отсутствующих столбцов.

## Примеры {#primery}

```yql
SELECT * WITHOUT foo, bar FROM my_table;
SELECT * WITHOUT IF EXISTS foo, bar FROM my_table;
```

```yql
PRAGMA simplecolumns;
SELECT * WITHOUT t.foo FROM my_table AS t
CROSS JOIN (SELECT 1 AS foo) AS v;
```
