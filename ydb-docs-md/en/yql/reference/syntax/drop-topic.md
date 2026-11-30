---
title: "DROP TOPIC"
url: "https://ydb.tech/docs/en/yql/reference/syntax/drop-topic?version=v26.1"
doc_path: "en/yql/reference/syntax/drop-topic"
version: "v26.1"
lang: "en"
source_path: "en/core/yql/reference/syntax/drop-topic.md"
vcs_url: "https://github.com/ydb-platform/ydb/tree/main/ydb/docs/en/core/yql/reference/syntax/drop-topic.md"
description: "DROP TOPIC deletes the specified topic. Syntax. DROP TOPIC <topic_path>; Examples. The following command will delete the topic named my_topic:"
revision: "9c5e63ba5b84c314d06a82f767c5a923e784ae33"
---

# DROP TOPIC

`DROP TOPIC` deletes the specified [topic](../../../concepts/datamodel/topic.md).

## Syntax

```yql
DROP TOPIC <topic_path>;
```

## Examples

The following command will delete the topic named `my_topic`:

```yql
DROP TOPIC my_topic;
```

## See also

- [CREATE TOPIC](create-topic.md)
- [ALTER TOPIC](alter-topic.md)
