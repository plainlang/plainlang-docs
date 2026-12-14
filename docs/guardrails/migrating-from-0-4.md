---
sidebar_position: 11
title: Migrating from 0.4
---

# Migrating from 0.4

∗∗∗plain 0.5 renames two frontmatter directives. There is no backward compatibility: a 0.4 specification is an error for a 0.5 agent or regeneration engine. Use your favorite coding agent to transform old ∗∗∗plain files to the 0.5 format. The steps below convert one module.

The [0.4 documentation](/docs/0.4/) stays available.

## What Changed

| 0.4 | 0.5 |
|---|---|
| `requires:` lists the root modules this module builds on | `base:` lists them, and they are called [base modules](./modules#module-kinds) |
| `import:` lists the import modules this module pulls in | `imports:` lists them |

Only the names change. The directives work exactly as they did in 0.4, and the other frontmatter fields (`description`, `exported_concepts`, `required_concepts`) are unchanged.

## Steps

1. **Rename `requires:` to `base:`** in the frontmatter of every module that has it. Keep the list of modules as it is.

2. **Rename `import:` to `imports:`** in the frontmatter of every module that has it. Keep the list of modules as it is.

## Before and After

A frontmatter in 0.4:

```yaml
---
description: "Task Manager Application"
import:
  - python-console-app-template
requires:
  - authentication-module
---
```

The same frontmatter in 0.5:

```yaml
---
description: "Task Manager Application"
imports:
  - python-console-app-template
base:
  - authentication-module
---
```
