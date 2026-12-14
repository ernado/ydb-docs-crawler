---
title: "Change database owner"
url: "https://ydb.tech/docs/en/yql/reference/syntax/alter_database/owner?version=v26.1"
doc_path: "en/yql/reference/syntax/alter_database/owner"
version: "v26.1"
lang: "en"
source_path: "en/core/yql/reference/syntax/alter_database/owner.md"
vcs_url: "https://github.com/ydb-platform/ydb/tree/main/ydb/docs/en/core/yql/reference/syntax/alter_database/owner.md"
description: "Changes the database owner. Only a database administrator can perform this operation. Syntax. ALTER DATABASE path OWNER TO user_name; Parameters."
revision: "780761e5730f9426e80edd01d9e643ba5ba3c423"
---

# Change database owner

Changes the database owner. Only a database administrator can perform this operation.

## Syntax

```yql
ALTER DATABASE path OWNER TO user_name;
```

### Parameters

- `path` — path to the database;
- `user_name` — name of the user who will become the database owner.

## Examples

Make user `user1` the owner of database `/Root/test`:

```yql
ALTER DATABASE `/Root/test` OWNER TO user1;
```
