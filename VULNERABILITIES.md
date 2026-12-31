# Claude Desktop: security findings and attack surface

Evidence-tagged findings from static RE on `Claude_20.3155.2.0_x64__pzs8sxrjxfjjc` and local artifacts on the audited Windows machine (31 Dec 2026). No analysed binary was executed. Every claim cites its source; `unknown` means not established, not absent.

## 1. Authenticated Users can read and write the SYSTEM-owned `cowork-vm-service` pipe

`observed`: `Get-CimInstance Win32_Service` shows `CoworkVMService` running as `LocalSystem`, `AUTO_START`, `WIN32_PACKAGED_PROCESS`, binary `cowork-svc.exe` (Go module `github.com/anthropics/cowork-win32-service/cmd/cowork-svc`), ETW-triggered on `\pipe\cowork-vm-service`.

`observed`: `\\.\pipe\cowork-vm-service` exists. `NtQuerySecurityObject` (OWNER|GROUP|DACL) plus `ConvertSecurityDescriptorToStringSecurityDescriptorW` returned:

```text
O:SYG:SYD:P(A;;FA;;;SY)(A;;FA;;;BA)(A;;FA;;;OW)(A;;0x12019b;;;AU)
```

- `SY`, `BA`, `OW`: full access (`FA`).
- `AU` (Authenticated Users): `0x12019b`, which includes `FILE_GENERIC_READ` (`0x120089`) and write bits (`0x2`, `0x10`, `0x100`).

`inferred`: any authenticated local account can open a read/write handle to a named pipe owned and served by a SYSTEM service. On a multi-user machine this widens the local attack surface beyond the desktop owner.
`unknown`: whether a malformed or crafted pipe message yields code execution, impersonation, or VM manipulation as SYSTEM. The pipe protocol was not reverse-engineered to that level; no exploit is claimed.

Reproduce the SDDL check with `NtQuerySecurityObject(..., 0x7, ...)` on `\\.\pipe\cowork-vm-service`.

## 2. Plaintext OAuth credential vault

`observed`: `C:\Users\amr01\.claude\.credentials.json`, 18,224 bytes, plaintext JSON. 14 entries for 13 distinct MCP services: `canva`, `figma`, `firecrawl`, `github`, `magnific`, `neon`, `perplexity`, `plugin:cloudflare:cloudflare`, `plugin:exa:exa`, `plugin:firecrawl:firecrawl`, `sentry-http`, `supabase`, `whop-api`. 8 entries carry `accessToken`, 8 carry `refreshToken`, 2 carry `clientSecret`. ACL grants FullControl to `NT AUTHORITY\SYSTEM`, `BUILTIN\Administrators`, and the user account.

`inferred`: any process running as the user (or any malware with user-level code execution) can read and replay those OAuth tokens and client secrets without touching DPAPI or the credential manager. Values were never extracted or published.

`observed`: `AppData\Local\Packages\Claude_pzs8sxrjxfjjc\LocalCache\Roaming\Claude\claude_desktop_config.json` (Oct 2026 profile) also holds inline environment values including `FIRECREW_API_KEY` and `PLAYWRIGHT_MCP_EXTENSION_TOKEN`.

## 3. ASAR integrity contradiction on a native addon

`observed`: `rea.analyze_javascript_application` on `app.asar` refused default integrity verification:

```text
node_modules/@ant/claude-native/claude-native-binding.node (unpacked)
declared_sha256: eb80c9b9a15287466cb2fe6940583f16ebf260ba37a3206a5055956c3228b205
calculated_sha256: 65c627bfd5f0af77707be3e2429c13a4d27a9077bc35a4f86c673d9913fd1ae1
```

`observed`: the installer/digest metadata disagrees with the on-disk native binding; consistent with post-archive signing or stripping. `unknown`: whether the difference is benign build signing or tampering. No signature verification of the addon was performed here.

## 4. Cross-service browser fingerprinting and identity linkage

`observed`: `ion-dist.asar/assets/v1/shared-0-Daxxal_x.js` hard-codes `siftBeaconKey:"99dfa2e716"`, `siftCdnHost:"s-cdn.anthropic.com"`, `segmentApiHost:"a-api.anthropic.com"`, `gtagMeasurementId:"AW-16632748715"`, `gtagMccMeasurementId:"AW-11477462985"`, `floodlightId:"DC-15684265"`, plus Stripe, hCaptcha, and Meta Pixel `_fbp` generation.

`observed`: `chunk-BnQ0p3Gt.js` passes `_setUserId` (Claude account ID) and `_setSessionId` (`activitySessionId` cookie) to Sift, then loads `s-122.js` with SRI pinning and calls `_trackPageview`. `s-122.js` builds 78 device and browser signals (canvas, WebGL GPU hash, OfflineAudioContext audio hash, math hash, incognito, ad blocker, timezone) and sends them through `new Image(1,1)` to `s-cdn.anthropic.com`, whose TLS certificate belongs to `Sift Science, Inc.` (`CN=b-0.hexagon-cdn.com`).

`observed` on this machine: cached 77-field beacon at 13 Dec 2026 02:05:22 GMT (`ui` absent on `/login`), plus `_fbp`, `ajs_anonymous_id`, `_dd_s_v2`, `anthropic-device-id`, `activitySessionId` cookies. `Network Persistent State` in Oct and Dec profiles records HTTP/3 connection state for `s-cdn.anthropic.com` and Intercom/hCaptcha hosts.

`inferred`: stable fingerprint hashes and an account ID are linked to a persistent third-party fraud/analytics vendor session, and the image GET is invisible to DevTools Fetch/XHR filters. `unknown`: what Sift or Anthropic stores server-side.

## 5. In-VM TLS interception proxy

`observed`: `coworkd.log` (25 Dec 2026) records an ephemeral CA generated in memory, written to `/usr/local/share/ca-certificates/mitm-proxy-ca.crt`, and `MITM proxy started on /var/run/mitm-proxy.sock`; RPC to host over vsock `CID=2 port=51234`; log copying to the host through `/dev/vport0p0`; boot-time updates of `sdk-daemon`, `sandbox-helper`, `cli-wrapper`, and `claude-shim` from `/dev/sdb1` (`smol-bin`).

`inferred` from Go build info (`github.com/anthropics/win-httpproxy`, `gvisor-tap-vsock`, `gvisor.dev/gvisor`): the SYSTEM service supplies the VM networking and HTTP proxy path. `unknown`: proxy allow/deny rules, which host processes inspect decrypted bytes, and whether any decrypted content leaves the machine.

## 6. Chrome native messaging bridge and device identifier

`observed`: `HKCU\Software\Google\Chrome\NativeMessagingHosts\com.anthropic.claude_browser_extension`; binary `chrome-native-host.exe` (Rust/tokio/mio, 1,333,584 B, SHA-256 `0a38b1f6e9aced1c2d17d400320d44a541586c589d956f5e057f8b99246a5176`). 132 imports including `CreateNamedPipeW`, `ConnectNamedPipe`, `GetNamedPipeClientProcessId`, `OpenProcessToken`, `GetTokenInformation`, `GetSecurityInfo`, `GetAce`, `ConvertSidToStringSidW`.

`observed` strings: pipe `\\.\pipe\claude-mcp-browser-bridge-<SID>` with SDDL `D:P(A;;GA;;;<SID>)`, `/result/bridge_device_id`, `/result/echo`, `chrome_native_host::presence`, marker file for Claude Desktop, `CLAUDE_LOG_LEVEL`.

`inferred`: the bridge restricts connections to the user's SID and exposes a `bridge_device_id` to the browser extension. `unknown`: which extension version is installed in Chrome (no manifest for `fcoeoabgfenejglbffodgkkbkcdhcgfn` or `dngcpimnedloihjnnfngkgjoidhnaolf` was found in the checked Chrome profile directories) and the full message schema of `/result/*`.

## 7. Background telemetry and 50 MCP servers

`observed`: `AppData\Roaming\Claude\claude_desktop_config.json` registers 50 MCP servers. Prior audit of the same package documented `disableEssentialTelemetry` / `disableNonessentialTelemetry` managed toggles defaulting to on, Sentry forwarding to `claude.ai/api/landfill/desktop/v1`, `/api/event_logging/`, Datadog RUM, GrowthBook, and `ant-did` UUID sent as `anthropic-device-id` on GrowthBook fetches. `chicago` computer-use and recording are off by default on this device (`enabled=false`, `allowedByDeviceManagement=true`, `recordingAllowedByDeviceManagement=true`).

## Negative checks (observed, scoped)

- No global keyboard hook APIs (`SetWindowsHookEx`, `GetAsyncKeyState`, `WH_KEYBOARD_LL`) found in `claude.exe`, Claude Code, or native helpers.
- All audited PE images: ASLR, DEP/NX, HighEntropyVA, 0 RWX sections; Electron host also enables CFG.
- No embedded PEM/RSA private key, `sk_live_`, or real leaked `AKIA`/`ghp_`/`xoxb-` secret in the first 16 MiB of audited targets. Substring hits for those prefixes in `app.asar` are Claude's own secret-scanner regex definitions.
- On the 3p/gateway deployment, `custom3p-setup.log` records `Datadog Browser SDK: No storage available for session. We will not send any data.`

## Priority order

1. Restrict or monitor access to `\\.\pipe\cowork-vm-service` if the machine has multiple local accounts; verify `cowork-svc.exe` pipe protocol before granting trust.
2. Protect `~/.claude/.credentials.json` and rotate OAuth tokens/client secrets if any untrusted local process has run as this user.
3. Block `s-cdn.anthropic.com` and `a-api.anthropic.com` at DNS/hosts level if the third-party fingerprint linkage is unacceptable; note this is client-side only and does not affect server-side records.
4. Verify the signature/provenance of `claude-native-binding.node` against the MSIX package hash.
