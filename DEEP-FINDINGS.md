# Claude Desktop: deeper reverse-engineering findings

Second pass on the same installed package (`Claude_20.3155.2.0_x64__pzs8sxrjxfjjc`, SHA-256 in [evidence/provenance.md](evidence/provenance.md)). The first report covered the Sift image beacon. This one covers the wiring behind that beacon, the persistent Windows service, the in-VM TLS interception proxy, the local device identifier, the client telemetry dictionary, and the native helper binaries. All claims are tagged `observed`, `inferred`, or `unknown`. No binary was executed.

## 1. Anthropic wires the Claude account ID into Sift explicitly

The 141-byte zstd module `sift-BWhdm2YU.js` (cached 13 Dec 2026 02:05:20 GMT) is a shim from claude.ai's frontend:

```js
import{i as e,n as t,r as n,t as r}from"./chunk-BnQ0p3Gt.js";
export{n as isSiftRumEvent,r as siftAllowed,t as siftUserId,e as startSift};
```

`chunk-BnQ0p3Gt.js` (6,794 bytes decompressed, cached at 02:05:21 GMT) contains the actual integration in function `N`:

```js
let d=e.globals._sift??=[];
d.push(["_setAccount",e.facts.sift.beaconKey]),
d.push(["_setTrackerUrl",e.facts.sift.cdnHost]),
d.push(["_setRedactedQueryParams",o]),
d.push(["_setUserId",t]);
let f=a(e,"activitySessionId");
f!==void 0&&u.test(f)&&d.push(["_setSessionId",f]);
let m=l(r),h=m?s:"/s.js";
e.loadScript(`https://${e.facts.sift.cdnHost}${h}`,m).then(()=>{
  e.globals._sift.push(["_trackPageview",{cacheStableSignals:!0}])
})
```

`observed`: `s="/js/s-122.js"`; `l(r)` detects a SHA-384 integrity string for SRI pinning; `o` is a list of 30+ query parameter names (`q`, `prompt`, `attachment`, `ssh_host`, `payment_intent_client_secret`, `code`, `signup_code`, `returnTo`, and others) passed to `_setRedactedQueryParams`, which `s-122.js` uses in `Ze` to strip sensitive values from URLs before hashing. `t` is passed to `_setUserId` and becomes `ui` in `K()`. `_setSessionId` takes the `activitySessionId` cookie if it matches a UUID, tying Sift's `S` field to Anthropic's own session cookie.

`observed`: the cached 77-field beacon on `/login` has no `ui`. On a signed-in page `ui` carries the Claude account ID, which matches the independent 78-field cache audit of 10 Dec 2026.

`resolved`: `ion-dist.asar/assets/v1/shared-0-Daxxal_x.js` (current 20.3155.2 package, char ~22039) hard-codes `siftBeaconKey:"99dfa2e716"` and `siftCdnHost:"s-cdn.anthropic.com"` in the same config object as `segmentApiHost:"a-api.anthropic.com"`, `gtagMeasurementId:"AW-16632748715"`, `gtagMccMeasurementId:"AW-11477462985"`, and `floodlightId:"DC-15684265"`. The Sift integration is shipped in the current build, not only fetched remotely. See [MASTER-REPORT.md](MASTER-REPORT.md) section 2.

The managed toggles `disableEssentialTelemetry` and `disableNonessentialTelemetry` in the Electron main process do not appear in the web assets that load `s-122.js`. `inferred`: those toggles govern Electron crash/analytics transport and do not gate the web-renderer Sift beacon.

Full code and offsets: [evidence/deep/sift-wiring.md](evidence/deep/sift-wiring.md).

## 2. A LocalSystem service starts automatically with the machine

`Get-CimInstance Win32_Service` and `sc.exe qc CoworkVMService` returned:

```text
SERVICE_NAME: CoworkVMService
TYPE               : 210  WIN32_PACKAGED_PROCESS
START_TYPE         : 2   AUTO_START
BINARY_PATH_NAME   : "C:\Program Files\WindowsApps\Claude_20.3155.2.0_x64__pzs8sxrjxfjjc\app\resources\cowork-svc.exe"
DISPLAY_NAME       : Claude
DESCRIPTION        : Desktop application for Claude.ai
DEPENDENCIES       : staterepository
SERVICE_START_NAME : LocalSystem
```

`sc.exe qtriggerinfo CoworkVMService` shows a custom ETW trigger (`1f81d131-3e60-4c76-9860-37334e4ffce3`) with data `\pipe\cowork-vm-service`. The service was `Running` at PID 5692 while Claude Desktop itself was not running. `cowork_vm_node.log` records the Desktop client calling `StartService` and polling for the named pipe.

The MSIX manifest declares `localSystemServices`, which is what allows the package to install and start this service. `cowork-svc.exe` is a 12,639,056-byte Go binary (SHA-256 `4dc07d9cb8f98c0114cb341e4577764a54008d56910ef77548cdeaa952c82a6b`). Its strings include `D:/job/src/packages/desktop/cowork-win32-service/vm/impersonate.go`, `[VM] mountPlan9Shares`, `Plan9 shares`, `cowork-vm-nat`, `host CA certificates`, and imports `vmcompute.dll`, `virtdisk.dll`, `computecore.dll`, `computenetwork.dll`, `winhttp.dll`, and `advapi32.dll`.

`observed`: a persistent SYSTEM-privileged Hyper-V/VM manager service installed by the app, with user-token impersonation for share mounting. `unknown`: the named pipe's DACL and whether a non-admin local process can connect to `\pipe\cowork-vm-service`.

## 3. The Cowork VM runs a TLS MITM proxy with an ephemeral CA

`AppData\Local\Claude-3p\logs\coworkd.log` (25 Dec 2026) contains these lines from inside the Linux workspace VM:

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
[updater] sdk-daemon update detected ... updated
[updater] sandbox-helper update detected ... updated
[updater] cli-wrapper update detected ... updated
[updater] claude-shim update detected ... updated
```

`observed`: the VM terminates its own HTTPS traffic through a local MITM proxy using a generated CA, communicates with the host over vsock, and copies logs to the host through a virtio port. Binaries named `sdk-daemon`, `sandbox-helper`, `cli-wrapper`, and `claude-shim` are updated from the host-provided `smol-bin` VHDX at boot.

`unknown`: the proxy's allow/deny rules, which host processes can read decrypted traffic, and whether decrypted content leaves the machine. The log proves interception, not exfiltration.

## 4. Stable device identity and WMI hardware query

`index.chunk-f5dm9mwu.js` defines `oAt()`, which reads `userData/ant-did` as base64, validates a UUID, checks `lstatSync` to require a plain file with `nlink === 1`, or creates a new `crypto.randomUUID()` and writes it back with mode 384 (`0600`). On this machine `AppData\Roaming\Claude\ant-did` decodes to a UUID. `mp()` caches it.

The same chunk attaches it as an HTTP header on GrowthBook feature-flag fetches:

```js
n=await u.net.fetch(t,{headers:{...i,...tAt()&&{"anthropic-device-id":Xpe(mp())},...}})
```

`observed`: the function `tAt()` calls `mp()` and returns `eAt` (initialized `true`), so the `anthropic-device-id` header is sent with feature-flag requests. `Xpe` strips non-printable characters from the UUID.

`index.pre.js` also contains `_b()`, which runs:

```js
powershell -NoProfile "Get-CimInstance -ClassName Win32_ComputerSystem | ConvertTo-Json"
```

to read `Manufacturer` and `Model`. `observed`: the surrounding default is `gb={screen:!0,deviceModelManufacturer:!1}`, so manufacturer/model collection is disabled unless enabled through the Sentry configuration.

## 5. Client-side telemetry dictionary (13,986 tokens)

`.vite/build/index.chunk-f5dm9mwu.js` line 14 contains a single dot-separated catalog of 13,986 distinct lowercase identifier tokens used as event property names. Selected groups:

- device and host: `device_id`, `device_id_kind`, `device_id_source`, `session_device_binding_lost`, `host_hash`, `hostname`, `os_build`, `gpu_device_id`, `gpu_driver_version`, `host_memory_gb`
- identity and auth: `credential_kind`, `bearer_token_type`, `auth_method`, `account_uuid`, `org_id`, `oauth_token`, `aws_access_key_id`
- content references: `prompt`, `file_path`, `file_name`, `read_file`, `clipboard`, `command`, `bash_command`, `transcript`
- computer use: `chicago`, `chicago_config`, `chicago_enabled_from`, `computer_app_screenshot`, `computer_read_clipboard`, `computer_write_clipboard`, `pixelValidation`, `screen_read`

`observed`: these names exist in the shipped client. Their presence is a catalog of measurable properties, not proof that every event carries every value. `chicago` is also visible in `main.log` as a GrowthBook config with `enabled=false`, `allowedByDeviceManagement=true`, `recordingAllowedByDeviceManagement=true`, and subgates `pixelValidation`, `clipboardGuard`, `maskFailClosed`, `consoleWindowGuard`, `win32MenuNeedsFullTier`, `menuBarTakesClicksOnly`. `observed`: computer use and recording are off on this device by default, and device management can permit recording.

`custom3p-setup.log` records `Datadog Browser SDK: No storage available for session. We will not send any data.` on this gateway-mode deployment. That is `observed` and narrows the earlier Datadog RUM finding to the 1p configuration.

## 6. Native helpers and Chrome integration

| Binary | Size | SHA-256 (first 16) | Notes |
|---|---|---|---|
| `cowork-svc.exe` | 12,639,056 | `4dc07d9cb8f9…` | LocalSystem service, Hyper-V/VHDX, user impersonation |
| `claude-ssh-askpass.exe` | 2,661,712 | `77c0380d576b…` | Go, SSH askpass UI |
| `claude-ssh-broker.exe` | 2,600,272 | `75d45206f33c…` | Go, named pipes, service control |
| `claude-ssh-proxy.exe` | 1,977,168 | `d2d12f1b2087…` | Go, `CreateProcessAsUserW`, SSH proxy |
| `claude-make-data-folder.exe` | 1,597,776 | `e64025e7192e…` | Go, data folder creation |
| `chrome-native-host.exe` | 1,333,584 | `0a38b1f6e9ac…` | `CreateNamedPipeW`, `GetNamedPipeClientProcessId`, `OpenProcessToken`, `RegOpenKeyExW` |

`HKCU\Software\Google\Chrome\NativeMessagingHosts\com.anthropic.claude_browser_extension` is registered. This is the Chrome native messaging bridge for Claude's browser extension.

No global keyboard hooks (`SetWindowsHookEx`, `GetAsyncKeyState`, `WH_KEYBOARD_LL`) were found in these helpers. Some Go runtime symbol strings contain substrings like `CryptUnprotectData` or `CreateService` from linked standard packages; those are library symbol tables, not evidence of a call site in Claude's code.

## 7. External host inventory

`app.asar` contains 219 distinct hostnames. `Cache\Cache_Data` on the 13 Dec profile contains 485 cached URL keys across 6 hosts: `assets-proxy.anthropic.com` (476), `s-cdn.anthropic.com` (2), `claude.ai` (2), `newassets.hcaptcha.com` (2), `downloads.claude.ai` (2), `js.hcaptcha.com` (1). `Network Persistent State` in both the Oct and Dec profiles records HTTP/3 connection state for `s-cdn.anthropic.com`, `widget.intercom.io`, `js.intercomcdn.com`, `api-iam.intercom.io`, and `api.hcaptcha.com`. That shows repeated connections to Sift's CDN across months, not a single cached artifact.

Presence of a hostname in bundled code is `observed` as a string, not proof of an active connection. Evidence files separate the two.

## Evidence files

- [evidence/deep/sift-wiring.md](evidence/deep/sift-wiring.md)
- [evidence/deep/cowork-service.md](evidence/deep/cowork-service.md)
- [evidence/deep/telemetry-and-identity.md](evidence/deep/telemetry-and-identity.md)
- [evidence/deep/endpoints.md](evidence/deep/endpoints.md)
