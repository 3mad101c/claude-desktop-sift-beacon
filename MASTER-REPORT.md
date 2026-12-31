# Claude Desktop: consolidated reverse-engineering report

This file assembles the values, code excerpts, artifacts, and conclusions from the three passes into one document. Earlier reports remain for the step-by-step trail: [DISCLOSURE.md](DISCLOSURE.md), [DEEP-FINDINGS.md](DEEP-FINDINGS.md), and [evidence/deep/master-values.md](evidence/deep/master-values.md).

Target: `Claude_20.3155.2.0_x64__pzs8sxrjxfjjc` (MSIX, signed `CN="Anthropic, PBC"`), plus cached web artifacts from profiles dated Oct 2026, 13 Dec 2026, and 28 to 29 Dec 2026. All analysis was static and read-only. No analysed binary was executed. Personal values are redacted throughout.

## 1. The short version

Claude Desktop ships a bundled web client (`ion-dist.asar`) with hard-coded configuration for Sift, Segment, Meta Pixel, Google Ads, hCaptcha, Stripe, and Datadog. When the renderer loads claude.ai, Anthropic's own `chunk-BnQ0p3Gt.js` initializes Sift with `_setAccount`, `_setTrackerUrl`, `_setUserId` (the Claude account ID), and `_setSessionId` (from `activitySessionId`), then loads the SRI-pinned `s-122.js` and calls `_trackPageview`. `s-122.js` computes 78 browser and device fingerprint signals and sends them through `new Image(1,1)` as a 1x1 GIF GET to `s-cdn.anthropic.com`, a hostname on Sift Science's hexagon CDN certificate. This matches an independent cache audit of 10 Dec 2026 and a captured beacon on 13 Dec 2026 02:05:22 GMT on this machine.

Alongside the web beacons, the MSIX package installs `CoworkVMService`, a `LocalSystem` auto-start Windows service that manages a Hyper-V workspace VM. Inside that VM, `coworkd.log` shows a TLS MITM proxy with an ephemeral CA, vsock RPC to the host, and log copying to the host. The Electron main process keeps a stable UUID in `ant-did` and sends it as `anthropic-device-id` on GrowthBook requests. The client's telemetry catalog has 13,986 property names. The local credential vault holds plaintext OAuth tokens and client secrets for 13 distinct MCP services.

## 2. Hard-coded production configuration

From `ion-dist.asar/assets/v1/shared-0-Daxxal_x.js`, char ~21000 to 24000. These are public client-side values shipped to every user.

| Key | Value |
|---|---|
| `siftBeaconKey` | `99dfa2e716` |
| `siftCdnHost` | `s-cdn.anthropic.com` |
| `segmentApiHost` | `a-api.anthropic.com` |
| `gtagMeasurementId` | `AW-16632748715` |
| `gtagMccMeasurementId` | `AW-11477462985` |
| `floodlightId` | `DC-15684265` |
| `googleOauthClientId` | `1062961139910-l2m55cb9h51u5cuc9c56eb3fevouidh9.apps.googleusercontent.com` |
| `googleOneTapClientId` | `1062961139910-ch6t4bjic58c92losvd23797v5jpqo41.apps.googleusercontent.com` |
| `stripePublishableKeyUS` | `pk_live_51MExQ9BjIQrRQnuxA9s9ahUkfIUHPoc3NFNidarWIUhEpwuc1bdjSJU9medEpVjoP4kTUrV2G8QWdxi9GjRJMUri005KO5xdyD` |
| `stripePublishableKeyIreland` | `pk_live_51REyrSBNUnCSzfs9yUvED4MEXaLQQ6pVzoRIf2DGv2SxJnmquGmGmPZaVRnvgZRX8h9gw9Mm1fq2LlRjlCTAV6hZ00cWXQZQEW` |
| `hcaptchaPartnerOnboardingSitekey` | `094c5ae0-9580-4762-8e94-9c1ef9000b0e` |
| `hcaptchaPartnerBridgeSitekey` | `9fdead64-b148-4084-92de-ae10f94e1d0c` |
| `hcaptchaFlowSitekeys` | `claude_web_login` `a8086506-2036-46f4-ae50-00d8be805efa`, `aws_marketplace` `326ea26c-fd9e-4eca-a806-aaea5b74caa2`, `trust_portal` `6602ba8e-451e-4df2-8486-ed3c1764ba64`, `oauth_consent` `91e2a8d8-760e-4422-a0b4-eed6fdc4b26e`, `console_login` `963269a8-e87c-4680-8486-015a90141f80`, `send_magic_link` `f1b21a9c-9100-4022-a928-8d5c29de2e6a`, `phone_send` `4c40699c-2c82-4788-970e-6316a768d294` |
| `claudeBrowserExtensionId` | `fcoeoabgfenejglbffodgkkbkcdhcgfn` |
| `antOnlyClaudeBrowserExtensionId` | `dngcpimnedloihjnnfngkgjoidhnaolf` |
| `claudeBrowserExtensionClientId` | `dae2cad8-15c5-43d2-9046-fcaecc135fa4` |
| `anthropicApiUrl` | `https://api.anthropic.com` |
| `kendPrivateApiUrl` | `https://api-staging.anthropic.com` |
| `mcpAppsSandboxProxyUrl` | `https://sandbox.claudemcpcontent.com/mcp_apps` |
| `gdriveFrameUrl` | `https://gdrive.claudeusercontent.com` |

This resolves the earlier `unknown` about where `e.facts.sift.beaconKey` and `e.facts.sift.cdnHost` come from. They are hard-coded in the current 20.3155.2 package, not supplied only by a remote response.

## 3. Beacon chain, line by line

1. `sift-BWhdm2YU.js` (141 bytes zstd, from `assets-proxy.anthropic.com/claude-ai/v2/assets/v1/`, 13 Dec 02:05:20 GMT) exports `startSift`, `siftAllowed`, `siftUserId`, `isSiftRumEvent` from `chunk-BnQ0p3Gt.js`.
2. `chunk-BnQ0p3Gt.js` (6,794 bytes zstd, 02:05:21 GMT) function `N` pushes `_setAccount(99dfa2e716)`, `_setTrackerUrl(s-cdn.anthropic.com)`, `_setRedactedQueryParams(o)`, `_setUserId(t)`, optionally `_setSessionId(activitySessionId)`, then loads `/js/s-122.js` with SRI pinning and calls `_trackPageview({cacheStableSignals:true})`.
3. `s-122.js` (58,420 bytes gzip-decompressed from cache, SHA-256 `6c29720ae17cb55028e53b7e2805aed6f02d2d40e8e5735b9fcf307df7f98d9a`) includes Crypto-js, fingerprintjs2, fingerprintjs v3, and detectIncognito. Line 25 `$` and `K` map 78 keys. `Ae.audio` renders an `OfflineAudioContext(1,5000,44100)` with a 10 kHz triangle oscillator and DynamicsCompressor for `fad`. A 2000x200 canvas test produces `cf`. WebGL produces `fvch`. Line 56 `rt` adds `random_`, `version_:"122"`, `beaconKey_`, `duration_`; `Xe` serializes to `k=v&...`; `ct` executes `new Image(1,1)` and sets `src = "https://" + t + "/images/" + random + ".gif?" + e`; the call site appends `&z=z`.
4. The cached response `2eec6ef89c029356_0` (13 Dec 02:05:22 GMT) contains `https://s-cdn.anthropic.com/images/472893.gif?bk=99dfa2e716&...&pfe=29&z=z` with 77 parameters. `ui` is absent because the page was `/login`. On signed-in pages `ui` carries the Claude account ID, for 78 parameters.
5. TLS certificate in the same cache entry: `O=Sift Science, Inc.`, `CN=b-0.hexagon-cdn.com`, SAN includes `s-cdn.anthropic.com`, connection IP `34.54.194.141`.

Full field list: [evidence/field-map.md](evidence/field-map.md). Full code excerpts: [evidence/s122-excerpts.md](evidence/s122-excerpts.md) and [evidence/deep/sift-wiring.md](evidence/deep/sift-wiring.md).

## 4. Other analytics in the same web bundle

- `_fbp` Meta Pixel generator at `shared-0-Daxxal_x.js` char 268531: builds `fb.1.<timestamp>.<random>` and stores it with `maxAgeSeconds:7776e3`. Click parameters `gclid`, `fbclid`, `ttclid`, `rdt_cid` are captured into `_gcl_aw`, `_fbc`, `_ttclid`, `_rdt_cid`. Consent object observed: `{analytics:true, marketing:false}` in `UC()`.
- `ProductAnalyticsEvent` at char 246610: `event_type`, `event_data` with `event_name`, `event_id`, `event_timestamp`, `account_uuid`, `organization_uuid`, `properties`, POSTed as JSON.
- `Segment ZLP` at char 278499: uses `log_segment_events`, consent and HIPAA gating, `account_uuid`, `organization_uuid`, `billing_type`, `surface`, and `px.track`, with `segmentApiHost: "a-api.anthropic.com"`.
- `frame-shell.html` posts `/api/frame/telemetry` with `X-Frame-Session-Id` and `build-git-hash`.
- `index.html` preloads `vendor-datadog-uI80RNpq.js`; `index.pre.js` initializes crash reporting unless `disableEssentialTelemetry` is set.

## 5. Native and system layer

- `CoworkVMService`: `LocalSystem`, `AUTO_START`, `WIN32_PACKAGED_PROCESS`, ETW-triggered on `\pipe\cowork-vm-service`, binary `cowork-svc.exe` (12,639,056 B, SHA-256 `4dc07d9cb8f98c0114cb341e4577764a54008d56910ef77548cdeaa952c82a6b`). Found running with Desktop closed.
- `coworkd.log`: in-VM MITM proxy on `/var/run/mitm-proxy.sock` with ephemeral CA at `/usr/local/share/ca-certificates/mitm-proxy-ca.crt`, vsock RPC `CID=2 port=51234`, log copying through `/dev/vport0p0`, and host-provided VHDX updates for `sdk-daemon`, `sandbox-helper`, `cli-wrapper`, `claude-shim`.
- `ant-did`: base64 UUID generated by `crypto.randomUUID()` in `index.chunk-f5dm9mwu.js` `oAt()`, sent as `anthropic-device-id` on GrowthBook fetches.
- `index.pre.js` `_b()`: `powershell -NoProfile "Get-CimInstance -ClassName Win32_ComputerSystem | ConvertTo-Json"` guarded by `deviceModelManufacturer:false` by default.
- `chicago` computer-use config in `main.log`: `enabled=false`, `allowedByDeviceManagement=true`, `recordingAllowedByDeviceManagement=true`, with 14 subgates.
- 13,986-token telemetry property catalog in `index.chunk-f5dm9mwu.js` line 14.

## 6. Local credential and configuration surface

- `~/.claude/.credentials.json`: 18,224 B plaintext JSON, 14 entries for 13 distinct MCP services (`canva`, `figma`, `firecrawl`, `github`, `magnific`, `neon`, `perplexity`, `plugin:cloudflare:cloudflare`, `plugin:exa:exa`, `plugin:firecrawl:firecrawl`, `sentry-http`, `supabase`, `whop-api`). 8 entries have `accessToken`, 8 have `refreshToken`, 2 have `clientSecret`. ACL grants FullControl to SYSTEM, Administrators, and `MOra\amr01`. Values were never read out or published.
- `AppData\Roaming\Claude\claude_desktop_config.json`: 50 MCP servers. The Oct 2026 MSIX virtualized profile config has 6 MCP servers with inline environment values including `FIRECREW_API_KEY` and `PLAYWRIGHT_MCP_EXTENSION_TOKEN`.
- Chrome native messaging host registered at `HKCU\Software\Google\Chrome\NativeMessagingHosts\com.anthropic.claude_browser_extension`, alongside `chrome-native-host.exe`.

## 7. Artifact hashes

| Artifact | Size | SHA-256 |
|---|---|---|
| `app\claude.exe` | 251,089,232 | `42bafd11c5daa11ce66423643de4a9debc6c983b8b4be880b030615a1b758bf0` |
| `app\resources\app.asar` | 155,520,904 | `3e17e6e6e17383b36331dfbb7bee29ac28909b12e7c70a70be85f55a39d1df12` |
| `app\resources\ion-dist.asar` | 186,141,369 | `89566774c8b0ef89cde2a8d37f8e95672ce6ef09e20ee206eac4c4ac82968024` |
| `cowork-svc.exe` | 12,639,056 | `4dc07d9cb8f98c0114cb341e4577764a54008d56910ef77548cdeaa952c82a6b` |
| Cache, GIF beacon | 6,338 | `a2b449a16a3dee509dcacc04a7ab72c0129f3e423b1cb255e35073c2da496ec9` |
| Cache, `s-122.js` | 25,404 | `e9876fbbf590750ba0080f801be4a628be0b828593108e3a99ac41495d82c307` |
| Cache, `sift-BWhdm2YU.js` | 4,315 | `cea42aff12476141ca60d961aaf323d8def6cbf491e3c6d7c539482cc86fb1c1` |
| Decompressed `s-122.js` | 58,420 | `6c29720ae17cb55028e53b7e2805aed6f02d2d40e8e5735b9fcf307df7f98d9a` |

## 8. What is still unknown

- Named pipe DACL for `\pipe\cowork-vm-service`.
- Decrypted traffic rules inside the in-VM MITM proxy, and whether any host component or remote service reads decrypted content.
- What Sift or Anthropic stores server-side after receiving the beacon.
- Exact SRI hash value and remote response that feeds `l(r)` at runtime.
- Whether `ui` was ever transmitted on this specific machine (no signed-in beacon was present in the local cache).

Every item above is stated as unknown because the evidence was not found, not because it was proven absent.
