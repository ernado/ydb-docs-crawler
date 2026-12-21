---
title: "WITH"
url: "https://ydb.tech/docs/en/yql/reference/syntax/select/with?version=v26.1"
doc_path: "en/yql/reference/syntax/select/with"
version: "v26.1"
lang: "en"
source_path: "en/core/yql/reference/syntax/select/with.md"
vcs_url: "https://github.com/ydb-platform/ydb/tree/main/ydb/docs/en/core/yql/reference/syntax/select/with.md"
description: "Specified after the data source in FROM and used to provide additional hints for table usage. Hints cannot be specified for subqueries and named expressions."
revision: "628a039b250b8d43945fdb2f0dc5d8d3a757f1df"
---

# WITH

Specified after the data source in `FROM` and used to provide additional hints for table usage. Hints cannot be specified for subqueries and [named expressions](../expressions.md#named-nodes).

In YDB, the available `WITH` parameters depend on the data source type. Format and schema parameters apply when reading external files and topic messages. They do not change the schema of a row-oriented or column-oriented table: use [ALTER TABLE](../alter_table/index.md) for that.

When working with [external file data sources](../../../../concepts/datamodel/external_data_source.md), you can additionally specify a number of parameters:

- `SCHEMA`: schema of the data being read, specified as a [structure](../../types/containers.md). You can use a `Struct<...>` type or a column list, for example, `SCHEMA = (key String, value Int32)`. In the column-list form, fields are nullable by default; `NOT NULL` suppresses the implicit optional wrapper but does not remove an explicitly specified `Optional` type. For example, `key String? NOT NULL` remains nullable. The `Struct<...>` form preserves the specified field types. For example, `SCHEMA = (key String NOT NULL, value Int32 NOT NULL)` and `SCHEMA = Struct<key:String, value:Int32>` define the same field types.
- `FORMAT`: data storage format in file storages in [federated queries](../../../../concepts/query_execution/federated_query/s3/formats.md). Allowed values: `csv_with_names`, `tsv_with_names`, `json_list`, `json_each_row`, `json_as_string`, `parquet`, `raw`.
- `COMPRESSION`: file compression format in file storages in [federated queries](../../../../concepts/query_execution/federated_query/s3/partition_projection.md). Valid values: [gzip](https://en.wikipedia.org/wiki/Gzip), [zstd](https://en.wikipedia.org/wiki/Zstd), [lz4](<https://en.wikipedia.org/wiki/LZ4_(compression_algorithm)>), [brotli](https://en.wikipedia.org/wiki/Brotli), [bzip2](https://en.wikipedia.org/wiki/Bzip2), [xz](https://en.wikipedia.org/wiki/XZ_Utils).
- `PARTITIONED_BY` - a list of [partitioning columns](../../../../concepts/query_execution/federated_query/s3/partitioning.md) of data in file storages in federated queries. Contains a list of columns in the order they are placed in the file storage.
- `projection.enabled` - a flag for enabling [extended data partitioning](../../../../concepts/query_execution/federated_query/s3/partition_projection.md). Valid values: `true`, `false`.
- `projection.<field_name>.type` - field type of [extended data partitioning](../../../../concepts/query_execution/federated_query/s3/partition_projection.md). Valid values: `integer`, `enum`, `date`.
- `projection.<field_name>.<options>` - extended properties of the field of [extended data partitioning](../../../../concepts/query_execution/federated_query/s3/partition_projection.md).

When reading from a [topic](../../../../concepts/datamodel/topic.md) in [streaming queries](../../../../dev/streaming-query/index.md), you can specify watermarks parameters:

- `WATERMARK` — expression for calculating the [watermark](../../../../dev/streaming-query/watermarks.md). Currently, only the write time to a [topic](../../../../concepts/datamodel/topic.md) with a constant delay is supported. Format: `__ydb_write_time - Interval("<delay>")`, where `<delay>` is specified in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601#Durations) format.
- `WATERMARK_GRANULARITY` — watermark generation frequency. The smaller it is, the higher the CPU consumption by the query and the lower the response latency. Only relevant for [streaming queries](../../../../dev/streaming-query/index.md). Specified in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601#Durations) format. Default value — 1 second.
- `WATERMARK_IDLE_TIMEOUT` — period after which an [idle partition](../../../../dev/streaming-query/watermarks.md#idle-partitions) will be excluded from the combined watermark calculation. Only relevant for [streaming queries](../../../../dev/streaming-query/index.md). Specified in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601#Durations) format. Default value — 5 seconds.

## Examples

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
