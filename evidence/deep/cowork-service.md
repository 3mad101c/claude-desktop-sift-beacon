# CoworkVMService and the in-VM MITM proxy

## Windows service (observed 31 Dec 2026)

```text
Name            : CoworkVMService
DisplayName     : Claude
Description     : Desktop application for Claude.ai
PathName        : "C:\Program Files\WindowsApps\Claude_20.3155.2.0_x64__pzs8sxrjxfjjc\app\resources\cowork-svc.exe"
StartName       : LocalSystem
StartMode       : Auto
State           : Running   (PID 5692, with Claude Desktop not running)
Type            : 210 WIN32_PACKAGED_PROCESS
Dependencies    : staterepository
Trigger         : CUSTOM 1f81d131-3e60-4c76-9860-37334e4ffce3 [ETW PROVIDER UUID]
                  DATA \pipe\cowork-vm-service
```

MSIX capabilities: `runFullTrust`, `localSystemServices`, `packagedServices`, `unvirtualizedResources`, `internetClient`.

`cowork-svc.exe`: 12,639,056 B, SHA-256 `4dc07d9cb8f98c0114cb341e4577764a54008d56910ef77548cdeaa952c82a6b`.
Go binary. Imports observed in string table: `vmcompute.dll`, `virtdisk.dll`, `computecore.dll`, `computenetwork.dll`, `winhttp.dll`, `advapi32.dll`, `crypt32.dll`, `iphlpapi.dll`, `wtsapi32.dll`.
Paths and messages observed: `D:/job/src/packages/desktop/cowork-win32-service/vm/impersonate.go`, `[VM] mountPlan9Shares`, `Plan9 shares`, `cowork-vm-nat`, `host CA certificates`, `[VHDX] Grew dynamic V`.

`cowork_vm_node.log` shows the Desktop client starting the service on demand:

```text
2026-12-14 23:56:34 [win-svc] CoworkVMService is stopped; starting it
2026-12-15 00:02:56 [win-svc] CoworkVMService answered on its pipe; start backoff cleared
```

## Linux VM daemon log (`AppData\Local\Claude-3p\logs\coworkd.log`, 25 Dec 2026)

```text
[logger] now copying this log to the host through /dev/vport0p0
[cli-plugin] listening on /run/coworkd/cli-plugin.sock
[ask-claude] listening on /run/coworkd/ask-claude.sock
[proxy] generating ephemeral CA certificate (private key in memory only)
[proxy] ephemeral CA generated (expires: 2027-12-25T19:59:09Z)
[proxy] ephemeral CA written to /usr/local/share/ca-certificates/mitm-proxy-ca.crt
[proxy] MITM proxy started on /var/run/mitm-proxy.sock
[rpc] connecting to host CID=2 port=51234
[updater] found smol-bin device: /dev/sdb1
[updater] sdk-daemon update detected (old=b654df9c... new=4af0026e...)
[updater] sandbox-helper update detected (old=046d6d15... new=634199f6...)
[updater] cli-wrapper update detected (old=... new=6d89a790...)
[updater] claude-shim update detected (old=... new=2eaf72c1...)
[updater] srt-settings.json update detected (old=ee22b65a... new=079b4041...)
```

VM hardening entries in the same log: `Yama ptrace_scope is 1`, poppler `pdfdetach` disabled, ImageMagick MSL coder disabled, memory-safety fixes in Pillow, libopenjp2, LibreOffice, and three freetype functions disabled.

## Native helper hashes

| File | Size | SHA-256 |
|---|---|---|
| `cowork-svc.exe` | 12,639,056 | `4dc07d9cb8f98c0114cb341e4577764a54008d56910ef77548cdeaa952c82a6b` |
| `chrome-native-host.exe` | 1,333,584 | `0a38b1f6e9ac...` (full in local notes) |
| `claude-ssh-askpass.exe` | 2,661,712 | `77c0380d576b...` |
| `claude-ssh-broker.exe` | 2,600,272 | `75d45206f33c...` |
| `claude-ssh-proxy.exe` | 1,977,168 | `d2d12f1b2087...` |
| `claude-make-data-folder.exe` | 1,597,776 | `e64025e7192e...` |

Chrome native messaging host key observed: `HKCU\Software\Google\Chrome\NativeMessagingHosts\com.anthropic.claude_browser_extension`.

## Unknowns

Named pipe DACL for `\pipe\cowork-vm-service`; proxy filter rules; whether decrypted VM HTTPS traffic is read by any host component or transmitted externally.
