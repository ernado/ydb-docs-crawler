---
title: "FROM"
url: "https://ydb.tech/docs/ru/yql/reference/syntax/select/from?version=v26.1"
doc_path: "ru/yql/reference/syntax/select/from"
version: "v26.1"
lang: "ru"
source_path: "ru/core/yql/reference/syntax/select/from.md"
vcs_url: "https://github.com/ydb-platform/ydb/tree/main/ydb/docs/ru/core/yql/reference/syntax/select/from.md"
description: "Источник данных для SELECT. В качестве аргумента может принимать имя таблицы, результат другого SELECT или именованное выражение. К именованным выражениям можно"
revision: "628a039b250b8d43945fdb2f0dc5d8d3a757f1df"
---

# FROM

Источник данных для `SELECT`. В качестве аргумента может принимать имя таблицы, результат другого `SELECT` или [именованное выражение](../expressions.md#named-nodes). К именованным выражениям можно обращаться [как к таблицам](from_as_table.md)(`FROM AS_TABLE`).

Чтобы объединить результаты чтения нескольких таблиц, используйте [UNION ALL](union.md#union-all). Каждая часть запроса задаёт свой источник в `FROM`.

Между `SELECT` и `FROM` через запятую указываются имена столбцов из источника или `*` для выбора всех столбцов.

## Примеры {#primery}

```yql
SELECT key FROM my_table;
```

```yql
SELECT * FROM
  (SELECT value FROM my_table);
```

```yql
$table_name = "my_table";
SELECT * FROM $table_name;
```
