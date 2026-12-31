# Claude Desktop: code-level reverse engineering

This pass uses the installed RE toolchain (`rea` MCP, `rea-foryou`, `objdump`, PE inspection, Go build-info reader, JavaScript application analyzer) rather than string greps alone. Evidence tags follow the same `observed` / `inferred` / `unknown` convention. No analysed binary was executed.

## Toolchain state

`re_inventory` resolved: Windows `python`, `node`, `git`, `java`, `dotnet`, `sqlite3`, `strings`, `objdump`, `adb`; Kali `file`, `strings`, `objdump`, `readelf`, `nm`, `jadx`, `apktool`, `binwalk`, `tshark`, `ghidra`, `r2`, `gdb`, `upx`, `7z`, `go`.

The `rea` native decompilation provider was blocked because its process inherited `JAVA_HOME=C:\Program Files\Eclipse Adoptium\jdk-21.0.12.101-hotspot`, which does not exist. A working JDK 21 is installed at `C:\Program Files\Eclipse Adoptium\jdk-21.0.13.10002-hotspot` (OpenJDK 21.0.13.1). Restarting the REA MCP with that `JAVA_HOME` enables Ghidra decompilation. Kali also has OpenJDK 25 with `/usr/bin/ghidra` and `radare2 6.0.5`.

## 1. Go module topology of the native helpers

`inspect_go_binary` read embedded Go build info from five helpers. All report `go1.25.14`, `-buildmode=exe`, `-ldflags="-s -w"` (stripped), `CGO_ENABLED=1`, `GOOS=windows`, `GOARCH=amd64`.

| Binary | Module | Notable dependencies |
|---|---|---|
| `cowork-svc.exe` | `github.com/anthropics/cowork-win32-service/cmd/cowork-svc` | `github.com/anthropics/win-httpproxy`, `containers/gvisor-tap-vsock`, `gvisor.dev/gvisor`, `Microsoft/go-winio`, `miekg/dns`, `inetaf/tcpproxy`, `insomniacslk/dhcp`, `linuxkit/virtsock` |
| `claude-ssh-askpass.exe` | `github.com/anthropics/ssh-askpass/cmd/claude-ssh-askpass` | `Microsoft/go-winio`, `golang.org/x/sys` |
| `claude-ssh-broker.exe` | `github.com/anthropics/ssh-askpass/cmd/claude-ssh-broker` | `Microsoft/go-winio`, `golang.org/x/sys` |
| `claude-ssh-proxy.exe` | `github.com/anthropics/ssh-askpass/cmd/claude-ssh-proxy` | `golang.org/x/sys` |
| `claude-make-data-folder.exe` | `github.com/anthropics/win32-data-folder` | `golang.org/x/sys` |

`chrome-native-host.exe` has no recognized Go build-info record. `objdump -p` shows imports `kernel32.dll`, `api-ms-win-core-synch-l1-2-0.dll`, `bcryptprimitives.dll`, `advapi32.dll`, `ntdll.dll`, matching `CreateNamedPipeW`, `ConnectNamedPipe`, `GetNamedPipeClientProcessId`, `OpenProcessToken`, and `RegOpenKeyExW`.

`inferred` from the dependency set: `cowork-svc.exe` implements a Windows HTTP proxy plus a gVisor-based user-space network stack over vsock, which fits the in-VM MITM proxy and `CID=2 port=51234` RPC seen in `coworkd.log`.

## 2. `claude.exe` PE structure and native capabilities

251,089,232 bytes, PE32+ x86_64, 15 sections. `.text` is 196,843,184 bytes (raw offset 1536); `.rdata` is 45,999,104 bytes (raw offset 196,845,056); `.rsrc` is 245,248 bytes.

Import directory has 7 DLLs: `CRYPT32.dll`, `DWrite.dll`, `KERNEL32.dll`, `VERSION.dll`, `WINMM.dll`, `WS2_32.dll`, `ntdll.dll`. Minimal imports are consistent with a static/embedded Electron runtime.

Native strings of interest with observed offsets:

- `os_crypt.encrypted_key`, `OSCrypt.DPAPIProvider.Status`, `OSCrypt.Win.KeyDecryptionError`, `CryptProtectData`, `CryptUnprotectData`, `CryptProtectMemory` (`0xdaccd18`, `0xdd2c6c0`, `0xe74ff18`): Chromium's Windows DPAPI credential store.
- `\\.\pipe\crashpad_%lu_`, `--initial-client-data=`, `metrics-dir` (`0xdbb35a0`): Crashpad crash reporter IPC.
- `\\.\pipe\chrome.sync.%u.%u.%lu` (UTF-16LE `0xdb10390`) and Mojo pipe SDDL `D:(A;;GA;;;SY)(A;;GA;;;BA)(A;;GA;;;OW)` (`0xddc4b40`): SYSTEM, Administrators, and owner full access.
- Electron security strings including `This renderer process has "webSecurity" disabled` and `Electron does not support WebAuthn PIN entry` (`0xbf09cd8`, `0xbefe1be`).

No global keyboard hook APIs (`SetWindowsHookEx`, `GetAsyncKeyState`, `WH_KEYBOARD_LL`) were found in `claude.exe` or the native helpers.

## 3. ASAR integrity contradiction

`rea.analyze_javascript_application` on `app.asar` refused default integrity verification and reported:

```text
logical_path: node_modules/@ant/claude-native/claude-native-binding.node
declared_sha256: eb80c9b9a15287466cb2fe6940583f16ebf260ba37a3206a5055956c3228b205
calculated_sha256: 65c627bfd5f0af77707be3e2429c13a4d27a9077bc35a4f86c673d9913fd1ae1
unpacked: true
```

`observed`: the unpacked native addon's bytes differ from the hash declared in the archive header, consistent with signing or post-processing after archiving. The analyzer was rerun with `integrity_policy=record-and-continue`; evidence `ev_b31cd3ba958df4add2875f3002decb24b9ece88d3da86bf40d3d7a130a682e20` retained 6,132 relevant files and reached resource limits on large minified chunks, so its semantic graph is `partial`, not complete.

## 4. API route, URL, and flag catalog

Extracted from the 2,131 extracted `app.asar` files and 6,678 extracted `ion-dist.asar` files:

- 1,738 distinct `/api/` and `/v1/` route strings
- 1,362 full URL strings with paths
- 1,061 identifiers matching `disable*|enable*|allow*|bypass*|force*`
- 19 internal codename families

Selected routes with observed frequency: `/api/account` (42), `/v1/code/sessions` (31), `/api/frame/artifacts` (25), `/v1/models` (21), `/api/desktop/` (13), `/api/event_logging/v2/batch` (11), `/v1/organizations/analytics/cost` (11), `/v1/oauth/token` (10), `/api/auth/session_reattest/webauthn/challenge` (10), `/v1/code/webhook-triggers` (10), `/api/frame/sync` (9), `/api/organizations/${e}/plugins/list-plugins` (9).

Selected flags: `bypassPermissions` (298), `forceLoginOrgUUID` (125), `disableAllHooks` (113), `allowDesktop` (113), `allowRootUnc` (71), `disableAutoMode` (76), `enableLogs` (59), `allowUnsandboxedCommands` (57), `disableEssentialTelemetry` (38), `disableNonessentialServices` (37), `disableAnalytics` (36).

Internal codenames by occurrence: `epitaxy` (5,475), `wiggle` (420), `lam_` (316), `chicago` (234), `operon` (149), `tarn` (137), `linenTower` (49), `briskSamphire` (24), `chicagoOnByDefault` (23), `session_device_binding` (23), `duskyPlover` (22), `frolickingThistle` (13), `amber_harbor` (8), `quiltedAcorn` (4), `plumKettle` (3).

`observed`: these names exist in shipped code. Their exact runtime semantics are not established for every codename; `chicago` is confirmed as the computer-use subsystem and `epitaxy` appears in workspace/code routing strings. Full lists: [evidence/deep/code-inventory.md](evidence/deep/code-inventory.md).

## 5. Bun AOT telemetry surface (Claude Code 2.1.358)

328,540,832 bytes, 36 PE sections. `.bunaot` (4,848 B), `.bunblt` (2,896,842 B), `.bundata` (59,932,672 B), `.buncode` (168,148,992 B), `.bundata` (8,473,088 B). 5 import DLLs: `api-ms-win-core-synch-l1-2-0.dll`, `bcrypt.dll`, `bcryptprimitives.dll`, `kernel32.dll`, `ntdll.dll`.

`event_logging` has 4 exact string hits, including `0x66a6057`:

```text
values may be added; treat an unknown value as absent.tengu_glittery_thompson
anthropic.devhttps://api.anthropic.com/api/event_logging/v2/batch
X25519MLKEM768:P-384:X25519:P-256/cookbook/claude-staging.ai
```

Other hits: `1p_event_logging_start`, `1p_event_after_growthbook_config`, `tengu_log_datadog_events`, `init_after_1p_event_logging` (`0x67daaa7`, `0x67ec662`). `tengu_` has 5,379 hits in the AOT string table, many concatenated; exact event boundaries require a Bun bytecode decoder.

Telemetry property strings visible in the same table near `0x64b70a0` include `plugin_id_hash`, `parentAgentId`, `mcpToolNameHash`, `skill_name_hash`, `errorMessageHash`, `inputLength`, `wall_elapsed_ms`, `bash_programs`, `x-claude-code-parent-agent-identifier`, `tengu_policy_limits_fetch`, `tengu_feature_sad`, `tengu_feature_ok`, `tengu_agent_tool_selected.is_async`. These are `observed` strings, not a reconstructed JSON payload.

The presence of `X25519MLKEM768:P-384:X25519:P-256` shows hybrid post-quantum key exchange support in the TLS stack.

## Evidence files

- [evidence/deep/code-inventory.md](evidence/deep/code-inventory.md)
