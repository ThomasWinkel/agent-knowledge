---
title: Visio automation scripts - watchdog against hidden modal dialogs
description: Read when an agent runs Visio COM or UI-test scripts - a modal dialog blocks the COM call silently; detect it from a second process and abort; dump a hung Visio with cdb first.
---

# Watchdog for Visio automation scripts

A modal dialog in Visio (Office `NUIDialog`, Win32 `#32770`, add-in message box) blocks the running COM call; the script waits without output until a tool timeout, often many minutes. `Application.AlertResponse` answers only some alerts (not dialogs opened by `DoCmd`, see [ribbon-ui-test](ribbon-ui-test.md)). Run the script in its own process and watch it from outside.

Watch and kill only the script's own Visio, not every one started after the watchdog: the user may open a drawing during a run (its security notice then counts as a blocking dialog, the abort kills the user's Visio). Own = started after the script and the command line has `-Embedding` (COM start: `/Automation -Embedding`, parent `svchost.exe`), or its parent chain (`Win32_Process.ParentProcessId`) reaches the script's process. Double-click and Start menu: parent `explorer.exe`, always a new process, the file does not land in the script's Visio (measured 2026-12, build 20729). In doubt not own. Two watchdogs at once would take each other's COM instances: run one after the other.

The script gets the PID of its Visio from the window, not from `Application.ProcessID`: [visio-shapesheet-calls](visio-shapesheet-calls.md).

Checks every 2 s, for the script's Visio processes:

- **Main window disabled**: a visible top-level window of class `VISIOA` with `IsWindowEnabled == false` = some modal dialog is open (catches every dialog type).
- **Dialog window**: visible top-level window of class `#32770` or `NUIDialog`; report its title (`GetWindowText`) and child texts (`EnumChildWindows` + `GetWindowText`). Re-check after ~3 s so short progress boxes do not count.
- **Stall**: the script's result file has not grown for N s (script logs line by line).
- **Timeout** in all.

On abort: kill the script process and those Visio processes, append the reason to the result file.

```csharp
// Add-Type in PowerShell; pids = the script's own Visio processes (above)
EnumWindows((h, l) => {
    GetWindowThreadProcessId(h, out uint pid);
    if (!pids.Contains(pid) || !IsWindowVisible(h)) return true;
    string cls = ClassName(h);
    if (cls == "VISIOA" && !IsWindowEnabled(h)) found.Add("main window disabled: " + Text(h));
    if (cls == "#32770" || cls == "NUIDialog") found.Add(cls + " | " + Text(h) + " | " + ChildTexts(h));
    return true;
}, IntPtr.Zero);
```

Verified 2026-11, Visio 2019 C2R x64: `DoCmd(2165)` (Page Setup, `#32770`) blocked the script; the watchdog reported both the `#32770` window with its texts and the disabled `VISIOA` window 7 s after start, then killed Visio.

## Dump a hung Visio before the kill

When Visio stops answering COM with no dialog (stall), a full dump taken before the kill shows where its UI thread waits. WinDbg from winget (`winget install Microsoft.WinDbg`; ProcDump is not in winget) ships `cdb.exe` in its app package. Attach non-invasively (`-pv`: no debug events, threads only suspended while attached), write the dump, detach (`qd`); no symbols needed for writing. Commands from a file avoid quoting trouble with paths in `-c`:

```powershell
$cdb = Join-Path (Get-AppxPackage Microsoft.WinDbg).InstallLocation 'amd64\cdb.exe'
$cmd = Join-Path $env:TEMP "cdb-$procId.txt"
".dump /ma /o `"$dumpPath`"`nqd" | Out-File $cmd -Encoding ascii
$p = Start-Process $cdb -ArgumentList "-pv -p $procId -cf `"$cmd`"" -RedirectStandardOutput "$dumpPath.cdb.txt" -WindowStyle Hidden -PassThru
if (-not $p.WaitForExit(180000)) { Stop-Process -Id $p.Id -Force }   # then kill Visio as usual
```

Also dump the script's own PowerShell process: it shows the COM call that waits (on a pipeline thread, not thread 0).

A Visio still running ~10 s after the script ended (`Quit()` returned, process stays): no dump needed, kill it by its Windows PID. Seen in 5 of 8 runs with `Quit()` right after a long add-in command and in 5 of 175 short script runs (Visio 2019 C2R x64 with a VSTO add-in, 2026-11). The dumps (~1.1-1.2 GB each) all showed the same: main thread idle in Visio's message loop (`win32u!NtUserWaitMessage` under `VISLIB`), managed threads only main + finalizer + one idle, no lock held (`!syncblk`), so the add-in was not busy. Cause unknown. The same idle state seen once in a Visio used by hand (build 20625, 2026-12): the X (`SC_CLOSE`) did nothing and `QueryCancelQuit` never fired; Visio closed as soon as the VSTO add-in was unchecked in Developer > `COM Add-ins`.

### Gotcha: cdb can leave the process frozen

`cdb -pv` suspends all threads; only a clean end (`qd`, `q`) resumes them. If `qd` is never reached and stdin is empty (script, agent shell), cdb exits and **every thread stays suspended**: the window hangs and COM calls time out, which looks like the hang you are after. Measured on throwaway processes (cdb 10.0.29708, 2026-12):

| `-c` | threads after |
|---|---|
| `~0e k 3; qd` or `~*k 3; ~0k 3; qd` | running |
| `~0e k 3; ~*k 3; qd` or `~0e k 3; ~0k 3; qd` | all suspended |
| `k 3` (no `qd`) | all suspended |

- `~0e <cmd>` takes the rest of the line as its command; another `~` command in it fails (`Ignoring recursive thread command`) and drops everything after it, `qd` too. Put commands on lines of their own in a `-cf` file, `qd` last.
- On a process that must live on, take the dump and read that instead of stacks from the live process. Check: `quit:` in the cdb output, and no thread left suspended: `(Get-Process -Id $procId).Threads | Where-Object { $_.ThreadState -eq 'Wait' -and $_.WaitReason -eq 'Suspended' }`.
- Repair: `NtResumeProcess` (ntdll, handle with `PROCESS_SUSPEND_RESUME` 0x0800) once per failed cdb run; a frozen Visio went on normally after it.

Read it later (first read downloads symbols, ~1 min; then seconds):

```powershell
& $cdb -z <dump> -y 'srv*C:\symbols*https://msdl.microsoft.com/download/symbols' -c '~*k 40; .loadby sos clr; ~*e !clrstack; !syncblk; !threads; q'
```

`.loadby sos clr` = SOS of .NET Framework 4 (VSTO add-ins); `lm m <AddInAssembly>*` lists the add-in modules. Visio has no public symbols: its frames show export names with large offsets (`VISLIB!MLFlushNotifies+0x2a80`), so read the boundaries to OLE/CLR/add-in frames.

Measured 2026-11, Visio 2019 C2R x64 build 20527 with a VSTO add-in, invisible instance: dump 846-858 MB in 2-6 s; PowerShell 5.1 237 MB in 1 s (once 64 s, cause unknown).
