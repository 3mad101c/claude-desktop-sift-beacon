# Endpoint and contact inventory

## Cached URL keys, 13 Dec 2026 profile

485 `1/0/<url>` keys in `AppData\Roaming\Claude\Cache\Cache_Data`:

| Host | Keys |
|---|---|
| `assets-proxy.anthropic.com` | 476 |
| `s-cdn.anthropic.com` | 2 |
| `claude.ai` | 2 |
| `newassets.hcaptcha.com` | 2 |
| `downloads.claude.ai` | 2 |
| `js.hcaptcha.com` | 1 |

The two `s-cdn.anthropic.com` keys are `/js/s-122.js` and `/images/472893.gif?...`.

## HTTP/3 connection state (`Network Persistent State`)

Observed in Oct 2026 (MSIX virtualized profile) and Dec 2026 (`AppData\Roaming\Claude`):

- `https://s-cdn.anthropic.com` (srtt 142949 us in Dec, 551992 us in Oct)
- `https://widget.intercom.io`
- `https://js.intercomcdn.com`
- `https://api-iam.intercom.io`
- `https://api.hcaptcha.com`
- `https://downloads.claude.ai`

## Cookie tracker names (values never read)

`.claude.ai`: `_fbp` (Meta Pixel), `ajs_anonymous_id` (Segment), `intercom-device-id-*`, `intercom-session-*`, `__stripe_mid`, `__stripe_sid`, `__ssid`, `anthropic-device-id`, `activitySessionId`, `lastActiveOrg`, `sessionKey`.
`claude.ai`: `_dd_s_v2` (Datadog RUM).

## Bundled string inventory vs observed contact

`app.asar` contains 219 distinct hostnames. Examples not seen in the local cache: `api-staging.anthropic.com`, `claude-ai.staging.ant.dev`, `login.microsoftonline.com`, `gmailmcp.googleapis.com`, `drivemcp.googleapis.com`, `microsoft365.mcp.claude.com`, `fonts.googleapis.com`, `cdn.jsdelivr.net`, `cdnjs.cloudflare.com`, `chromewebstore.google.com`, `www.loom.com`. These are strings in shipped code. Their presence does not prove active network contact on this machine.
