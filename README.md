<h1 align="center">Reclass Net - Memory Structure Reclassification Tool for Windows 10/11</h1>

<p align="center"><i>Reclass Net is a live process memory inspector that rebuilds raw bytes into addressable, editable node trees. This page documents its requirements, settings, CLI switches, shortcuts, and known Windows 10/11 failure modes for reverse engineers, modders, and toolchain integrators.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-166534?style=flat&labelColor=555" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-7c3aed?style=flat&labelColor=555" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Reclass Net on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://wolftechrepo.github.io/reclass-net/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#backend-comparison">Backend Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Reclass Net attaches to a running Windows process, enumerates its modules, and lets you lay custom class definitions over any address so raw memory becomes a navigable tree of typed fields, pointers, and arrays.

### What It Does

Reclass Net reads and writes process memory through a selectable backend, then renders the result as a node hierarchy you define yourself. Pointers resolve inline, values are editable in place, and the resulting layout can be saved as a reusable class so a structure discovered once can be re-applied after a restart or offset shift.

### Who It Is For

Reverse engineers mapping undocumented structs, game modders tracking player and entity data, and toolchain authors who need a lightweight Windows-native memory editor that exports reproducible node definitions. It is not a debugger and does not handle breakpoints, stack walking, or disassembly.

### What Ships in the Build

The installer deploys the GUI executable, a 32-bit helper process used for cross-bitness attachment, the native plugin host, and a set of bundled plugins (standard node types, pointer helpers, and an XML/JSON serializer). Plugin DLLs live alongside the executable and load on startup.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 1809 (64-bit) | Windows 11 22H2 or later |
| CPU | Dual-core x64, 1.8 GHz | Quad-core x64, 3.0 GHz or faster |
| RAM | 2 GB | 8 GB (16 GB when inspecting large heaps) |
| Display | 1280x720, 100% DPI | 1920x1080, 125% DPI, single-monitor |
| Storage | 150 MB for install plus plugin cache | 500 MB free for logs and saved classes |
| Privileges | Standard user for same-integrity targets | SeDebugPrivilege for elevated targets |

## Key Features

* **Node Tree Editor** , defines nested structs, unions, pointers, and arrays against a live address and edits values inline.
* **Inline Pointer Resolution** , follows multi-level pointer chains as you type offsets, without manual re-navigation.
* **Process Attach and Detach** , enumerates modules and PEB data from any process the current integrity level can open.
* **Class Persistence** , saves node layouts to disk so a mapped structure can be reloaded against a new process instance.
* **Native Plugin Host** , loads third-party node types and readers from the plugin directory at startup.
* **Backend Switching** , moves between native, kernel-assisted, and remote helper read paths at runtime.
* **Value Diffing** , highlights fields that changed between snapshots to isolate counters and state flags.
* **Export Serializers** , writes node definitions to XML and JSON for consumption by external tools.

## Configuration

### Configuration files and folders

| Path | Purpose |
|---|---|
| `%APPDATA%\ReclassNet\settings.json` | Global settings: backend selection, theme, update channel, logging level. |
| `%APPDATA%\ReclassNet\keybinds.json` | User keybind overrides applied over the shipped defaults. |
| `%LOCALAPPDATA%\ReclassNet\classes\` | Saved node class definitions and per-process structure layouts. |
| `%LOCALAPPDATA%\ReclassNet\logs\` | Rolling log files, capped by the log rotation setting. |
| `%PROGRAMDATA%\ReclassNet\plugins\` | Machine-wide plugin DLLs loaded for all users. |
| `%PROGRAMDATA%\ReclassNet\backends.json` | Backend registry describing available memory-access modules. |

### Key settings

| Setting | Default | Notes |
|---|---|---|
| `backend.default` | `native` | Choices: `native`, `helper32`, `kernel`. Change requires a re-attach. |
| `ui.theme` | `dark` | `dark` or `light`; applies on next window creation. |
| `update.channel` | `stable` | `stable` or `beta`; controls the auto-update feed. |
| `logging.level` | `info` | `error`, `warn`, `info`, `debug`. `debug` grows logs quickly. |
| `startup.checkUpdates` | `true` | Set to `false` to skip the update probe at launch. |
| `editor.autoSaveInterval` | `300` | Seconds between automatic class file writes. `0` disables. |
| `memory.followPointers` | `true` | Resolve pointer chains inline or show raw addresses only. |

## Backend Comparison

| Backend | Read Latency (avg) | Max Target Bitness | Elevation Required | Best For |
|---|---|---|---|---|
| Native | ~1.2 ms per 4 KB read | Same as host | No | Standard same-integrity targets and day-to-day editing |
| Helper32 | ~2.8 ms per 4 KB read | 32-bit targets from 64-bit host | No | Cross-bitness inspection of WoW64 processes |
| Kernel | ~0.4 ms per 4 KB read | Both, unrestricted | Yes (driver load) | Protected processes and high-volume scanning |

## Keyboard Shortcuts

| Action | Shortcut |
|---|---|
| Open process selector | `Ctrl+O` |
| Attach to highlighted process | `Enter` |
| Detach from current process | `Ctrl+D` |
| Add new node at selection | `Insert` |
| Delete selected node | `Delete` |
| Edit selected value | `F2` |
| Copy address as hex | `Ctrl+Shift+C` |
| Toggle pointer following | `Ctrl+P` |
| Save current class | `Ctrl+S` |
| Search memory for value | `Ctrl+F` |

## Command-Line Options

| Flag | Argument | Purpose |
|---|---|---|
| `--attach` | `<pid>` | Attaches to the given process ID on startup. |
| `--class` | `<path>` | Loads a saved class file and applies it to the current target. |
| `--backend` | `native\|helper32\|kernel` | Overrides the configured backend for this session only. |
| `--read` | `<address>:<size>` | Dumps raw bytes at address and exits, no GUI window. |
| `--plugins` | `<dir>` | Loads plugins from a directory other than the default. |
| `--log-level` | `error\|warn\|info\|debug` | Sets log verbosity for the process lifetime. |
| `--no-update` | none | Skips the startup update check. |
| `--export` | `xml\|json` | Emits the loaded class tree in the chosen format and exits. |

```bash
ReclassNet.exe --attach 14532 --class "%LOCALAPPDATA%\ReclassNet\classes\PlayerEntity.xml" --backend native --log-level debug
```

| Exit Code | Meaning |
|---|---|
| `0` | Success, operation completed and process exited cleanly. |
| `2` | Attach failed, target PID not found or access denied. |
| `3` | Class file failed to parse or referenced an unknown node type. |
| `4` | Backend unavailable, driver or helper not loaded. |
| `5` | Export target path not writable. |

## Troubleshooting

### Attach returns access denied on a live process

The target runs at a higher integrity level than Reclass Net, so OpenProcess is rejected before any read occurs.
1. Confirm the target's integrity level via Process Explorer's Integrity column.
2. Relaunch Reclass Net with "Run as administrator" so SeDebugPrivilege is available.
3. If the failure persists, switch the backend to `kernel` and ensure the driver is loaded.
4. Check that no application-level anti-cheat or EDR policy blocks handle acquisition on that PID.

### Helper32 backend fails to start for a 32-bit target

The 32-bit helper process cannot be spawned when the 64-bit host lacks the WoW64 subsystem or the helper binary is missing.
1. Verify `ReclassNet.Helper32.exe` exists next to the main executable.
2. Confirm WoW64 is present with `dism /online /get-featureinfo /featurename:ServerCore-WOW64` on server SKUs.
3. Switch the backend to `native` if the host is itself 32-bit.
4. Restart Reclass Net so the helper IPC channel is recreated on a clean pipe.

### Pointer chains resolve to zero after a game update

A build change shifted struct offsets, so stored class definitions no longer describe the memory layout.
1. Reopen the class and re-read the first few offsets against a fresh module base.
2. Use the value search (`Ctrl+F`) to re-locate the known field value in the new layout.
3. Update offsets in the node editor and save the class under a new name to preserve the old layout.
4. Enable `memory.followPointers` and inspect the intermediate levels for null or invalid addresses.

### Kernel backend reports driver load blocked

Windows 10/11 blocks the driver due to signature enforcement or Secure Boot policy.
1. Confirm Secure Boot state with `Confirm-SecureBootUEFI` in an elevated PowerShell.
2. Check Windows Event Viewer under System for Code Integrity events referencing the driver.
3. Fall back to `native` or `helper32` backends for targets that do not require kernel access.
4. Do not disable signature enforcement on production machines; use a test host instead.

## FAQ

### Can Reclass Net reopen a structure definition against a different process?

Yes. Saved classes under `%LOCALAPPDATA%\ReclassNet\classes\` are process-agnostic. After attaching to a new PID you reload the class and re-base it against the new module address, and the same node tree applies.

### Does the node editor write to memory immediately or on commit?

Edits are written on commit, which fires when you leave the field or press `F2` to confirm. The auto-save interval applies only to class files on disk, not to target process memory.

### What happens to plugin DLLs if the ABI changes between versions?

Plugins compiled against a newer node interface refuse to load and are logged at `warn` level. Keep the previous plugin DLLs in `%PROGRAMDATA%\ReclassNet\plugins\` until upstream releases a matching build.

## Notes

Reclass Net is an independent Windows tool; Windows, Windows 10, and Windows 11 are trademarks of Microsoft Corporation. Plugin authors and bundled serializer formats remain the property of their respective maintainers.