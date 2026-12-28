---
title: "Change database owner"
url: "https://ydb.tech/docs/en/yql/reference/syntax/alter_database/owner?version=v26.1"
doc_path: "en/yql/reference/syntax/alter_database/owner"
version: "v26.1"
lang: "en"
source_path: "en/core/yql/reference/syntax/alter_database/owner.md"
vcs_url: "https://github.com/ydb-platform/ydb/tree/main/ydb/docs/en/core/yql/reference/syntax/alter_database/owner.md"
description: "Experimental feature. This feature is under development and is disabled by default by the enable_alter_database flag."
revision: "14471ed9e0a2a78da0fdfa2e326f2dd2974d5aff"
---

# Change database owner

> [!WARNING]
> **Experimental feature**
>
> This feature is under development and is disabled by default by the [`enable_alter_database`](../../../../reference/configuration/feature_flags.md) flag.
>
> Its behavior may change without backward compatibility, and the feature may never become generally available. Enabling the flag may cause errors, cluster instability, or make it impossible to change the YDB version. Do not enable this flag in production clusters. [Learn more](../../../../reference/configuration/feature_flags.md#experimental).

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
