---
title: "ALTER DATABASE"
url: "https://ydb.tech/docs/en/yql/reference/syntax/alter_database/?version=v26.1"
doc_path: "en/yql/reference/syntax/alter_database/"
version: "v26.1"
lang: "en"
source_path: "en/core/yql/reference/syntax/alter_database/index.md"
vcs_url: "https://github.com/ydb-platform/ydb/tree/main/ydb/docs/en/core/yql/reference/syntax/alter_database/index.md"
description: "Experimental feature. This feature is under development and is disabled by default by the enable_alter_database flag."
revision: "14471ed9e0a2a78da0fdfa2e326f2dd2974d5aff"
---

# ALTER DATABASE

> [!WARNING]
> **Experimental feature**
>
> This feature is under development and is disabled by default by the [`enable_alter_database`](../../../../reference/configuration/feature_flags.md) flag.
>
> Its behavior may change without backward compatibility, and the feature may never become generally available. Enabling the flag may cause errors, cluster instability, or make it impossible to change the YDB version. Do not enable this flag in production clusters. [Learn more](../../../../reference/configuration/feature_flags.md#experimental).

Changes database settings.

## Syntax

```yql
ALTER DATABASE path action;
```

### Parameters

- `path` — path to the database;

- `action` — any of the database modification actions described below:

  - [Change database owner](owner.md).
  - [Change database settings](settings.md).
