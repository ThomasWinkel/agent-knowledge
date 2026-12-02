---
title: .NET Framework
description: ".NET Framework 4.x (net48) runtime: where its classes behave differently from modern .NET or from the docs - gotchas and workarounds."
---

> **Agents:** read [the knowledge base guide](../../AGENTS.md) first.

# .NET Framework

Classes of .NET Framework 4.x (net48, e.g. Office add-ins) that behave differently from modern .NET or from what their docs suggest. Read the matching file before relying on such a class in net48 code.

## Key facts

- `Path.Combine` throws `ArgumentException` for quotes or `|` in a path (modern .NET does not): [path-invalid-chars](path-invalid-chars.md).
- `GZipStream` does not notice cut-off data and writes nothing for empty input: [gzipstream](gzipstream.md).

<!-- BEGIN GENERATED CONTENTS: do not edit, run `python .knowledge-base/manage.py index` -->
## Contents

- [GZipStream in .NET Framework](gzipstream.md) — Read when net48 code packs or unpacks GZip (System.IO.Compression.GZipStream) and must detect damaged data or handle empty input.
- [Path methods and invalid characters in .NET Framework](path-invalid-chars.md) — Read when net48 code builds paths from a user setting (Path.Combine, Path.GetFileName ...) that may hold quotes or other characters no path holds.
<!-- END GENERATED CONTENTS -->
