---
title: Path methods and invalid characters in .NET Framework
description: Read when net48 code builds paths from a user setting (Path.Combine, Path.GetFileName ...) that may hold quotes or other characters no path holds.
---

# Path methods and invalid characters in .NET Framework

Measured with .NET Framework 4.8 (Windows PowerShell 5.1, CLR 4.0.30319.42000).

- `Path.Combine("C:\a|b", "x")` and `Path.Combine("\"C:\a\"", "x")` throw `ArgumentException` ("Illegal characters in path"). Modern .NET (Core 2.1+) does not check: the same call returns the joined string.
- Real trap: Windows Explorer "Copy as path" puts quotes around the path; a user pastes `"C:\Articles"` into a folder setting.
- `Directory.Exists` / `File.Exists` with such a path return `false`, no throw. `Directory.CreateDirectory`, `Directory.GetFiles`, `File.OpenRead` throw `ArgumentException`; with a `:` after the drive (`C:\a:b\x`) they throw `NotSupportedException` instead.

## Recipe

Path text from a setting, used where a throw would hurt (UI refresh, idle handler, timer tick):

```csharp
// Never throws; the file call that follows fails (Exists: false) or throws where it is caught anyway.
static string Join(string root, string name) => root.TrimEnd('\\', '/') + "\\" + name;
```

- Catch `ArgumentException` and `NotSupportedException` next to `IOException` / `UnauthorizedAccessException` around file calls with user paths.
- Or trim quotes when the setting is saved: `value.Trim().Trim('"')`.
