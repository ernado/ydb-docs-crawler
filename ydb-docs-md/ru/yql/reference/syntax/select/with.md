---
title: "WITH"
url: "https://ydb.tech/docs/ru/yql/reference/syntax/select/with?version=v26.1"
doc_path: "ru/yql/reference/syntax/select/with"
version: "v26.1"
lang: "ru"
source_path: "ru/core/yql/reference/syntax/select/with.md"
vcs_url: "https://github.com/ydb-platform/ydb/tree/main/ydb/docs/ru/core/yql/reference/syntax/select/with.md"
description: "Задается после источника данных во FROM и используется для указания дополнительных подсказок использования таблиц. Подсказки нельзя задать для подзапросов и име"
revision: "628a039b250b8d43945fdb2f0dc5d8d3a757f1df"
---

# WITH

Задается после источника данных во `FROM` и используется для указания дополнительных подсказок использования таблиц. Подсказки нельзя задать для подзапросов и [именованных выражений](../expressions.md#named-nodes).

В YDB набор параметров `WITH` зависит от типа источника данных. Параметры формата и схемы используются при чтении внешних файлов и сообщений топика. Они не изменяют схему строковой или колоночной таблицы: для этого используется [ALTER TABLE](../alter_table/index.md).

При работе с [внешними файловыми источниками данных](../../../../concepts/datamodel/external_data_source.md) можно дополнительно указывать ряд параметров:

- `SCHEMA` — схема читаемых данных в виде [структуры](../../types/containers.md). Можно указать тип `Struct<...>` или список колонок, например `SCHEMA = (key String, value Int32)`. В форме списка колонок поля по умолчанию допускают `NULL`; `NOT NULL` отключает неявную обёртку `Optional`, но не удаляет явно указанный опциональный тип. Например, `key String? NOT NULL` остаётся опциональным. Форма `Struct<...>` сохраняет указанные типы полей. Например, `SCHEMA = (key String NOT NULL, value Int32 NOT NULL)` и `SCHEMA = Struct<key:String, value:Int32>` задают одинаковые типы полей.
- `FORMAT` - формат хранимых данных в файловых хранилищах в [федеративных запросах](../../../../concepts/query_execution/federated_query/s3/formats.md). Допустимые значения: `csv_with_names`, `tsv_with_names`, `json_list`, `json_each_row`, `json_as_string`, `parquet`, `raw`.
- `COMPRESSION` - формат сжатия файлов в файловых хранилищах в [федеративных запросах](../../../../concepts/query_execution/federated_query/s3/partition_projection.md). Допустимые значения: [gzip](https://ru.wikipedia.org/wiki/Gzip), [zstd](https://ru.wikipedia.org/wiki/Zstandard), [lz4](https://ru.wikipedia.org/wiki/LZ4), [brotli](https://ru.wikipedia.org/wiki/Brotli), [bzip2](https://ru.wikipedia.org/wiki/Bzip2), [xz](https://ru.wikipedia.org/wiki/XZ).
- `PARTITIONED_BY` - список [колонок партиционирования](../../../../concepts/query_execution/federated_query/s3/partitioning.md) данных в файловых хранилищах в федеративных запросах. Содержит список колонок в порядке их размещения в файловом хранилище.
- `projection.enabled` - флаг включения [расширенного партиционирования данных](../../../../concepts/query_execution/federated_query/s3/partition_projection.md). Допустимые значения: `true`, `false`.
- `projection.<field_name>.type` - тип поля [расширенного партиционирования данных](../../../../concepts/query_execution/federated_query/s3/partition_projection.md). Допустимые значения: `integer`, `enum`, `date`.
- `projection.<field_name>.<options>` - расширенные свойства поля [расширенного партиционирования данных](../../../../concepts/query_execution/federated_query/s3/partition_projection.md).

При чтении из [топика](../../../../concepts/datamodel/topic.md) в [потоковых запросах](../../../../dev/streaming-query/index.md) можно указывать параметры watermarks:

- `WATERMARK` — выражение для вычисления [watermark](../../../../dev/streaming-query/watermarks.md). Сейчас поддерживается только время записи в [топик](../../../../concepts/datamodel/topic.md) с константной задержкой. Формат: `__ydb_write_time - Interval("<delay>")`, где `<delay>` задаётся в формате [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601#Durations).
- `WATERMARK_GRANULARITY` — периодичность генерации watermarks. Чем она меньше, тем больше потребление CPU запросом и тем меньше задержка ответа. Имеет смысл только для [потоковых запросов](../../../../dev/streaming-query/index.md). Задаётся в формате [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601#Durations). Значение по умолчанию — 1 секунда.
- `WATERMARK_IDLE_TIMEOUT` — период, после которого [простаивающая партиция](../../../../dev/streaming-query/watermarks.md#idle-partitions) будет исключена из вычисления объединённого watermark. Имеет смысл только для [потоковых запросов](../../../../dev/streaming-query/index.md). Задаётся в формате [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601#Durations). Значение по умолчанию — 5 секунд.

## Примеры {#primery}

```yql
SELECT key, value
FROM my_source.`path/to/data/`
WITH (
    FORMAT = json_each_row,
    SCHEMA = (key String, value Int32)
);
```

```yql
SELECT
    *
FROM
    my_topic
WITH (
    FORMAT = json_each_row,
    SCHEMA = (
        ts String
    ),
    WATERMARK = __ydb_write_time - Interval("PT5S"),
    WATERMARK_GRANULARITY = "PT1S",
    WATERMARK_IDLE_TIMEOUT = "PT5S"
);
```
