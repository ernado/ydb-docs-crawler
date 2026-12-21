---
title: "DROP EXTERNAL DATA SOURCE"
url: "https://ydb.tech/docs/ru/yql/reference/syntax/drop-external-data-source?version=v26.1"
doc_path: "ru/yql/reference/syntax/drop-external-data-source"
version: "v26.1"
lang: "ru"
source_path: "ru/core/yql/reference/syntax/drop-external-data-source.md"
vcs_url: "https://github.com/ydb-platform/ydb/tree/main/ydb/docs/ru/core/yql/reference/syntax/drop-external-data-source.md"
description: "Удаляет указанный внешний источник данных. Если внешнего источника данных с таким именем не существует, возвращается ошибка. Пример."
revision: "628a039b250b8d43945fdb2f0dc5d8d3a757f1df"
---

# DROP EXTERNAL DATA SOURCE

Удаляет указанный [внешний источник данных](../../../concepts/datamodel/external_data_source.md).

Если внешнего источника данных с таким именем не существует, возвращается ошибка.

## Пример {#primer}

```yql
DROP EXTERNAL DATA SOURCE my_external_data_source;
```
