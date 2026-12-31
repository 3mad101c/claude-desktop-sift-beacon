# Third-party and device identifiers in Chromium Cookies databases

Read-only SQLite query on three copied `Network/Cookies` files. Only `host_key`, `name`, `length(encrypted_value)`, and expiry were read. Cookie values were never decrypted or published.

## 13 Dec 2026 profile (`AppData\Roaming\Claude\Network\Cookies`, 11 rows)

| Host | Name | Encrypted value length |
|---|---|---|
| `.claude.ai` | `_fbp` | 99 |
| `.claude.ai` | `ajs_anonymous_id` | 111 |
| `.claude.ai` | `__ssid` | 99 |
| `claude.ai` | `_dd_s_v2` | 190 |
| `claude.ai` | `activitySessionId` | 99 |
| `claude.ai` | `anthropic-device-id` | 99 |
| `.claude.ai` | `CH-prefers-color-scheme` | 67 |
| `.claude.ai` | `__cf_bm` (two rows) | 262, 261 |
| `.claude.ai` | `cf_clearance` | 1346 |
| `.hcaptcha.com` | `__cf_bm` | 262 |

## Oct 2026 MSIX virtualized profile (`Packages\Claude_pzs8sxrjxfjjc\LocalCache\Roaming\Claude\Network\Cookies`, 22 rows)

Additional names beyond the 13 Dec profile:

| Host | Name | Encrypted value length |
|---|---|---|
| `.claude.ai` | `intercom-device-id-lupk8zyo` | 99 |
| `.claude.ai` | `intercom-session-lupk8zyo` | 429 |
| `.claude.ai` | `__stripe_mid` | 105 |
| `.claude.ai` | `__stripe_sid` | 105 |
| `.claude.ai` | `lastActiveOrg` | 99 |
| `.claude.ai` | `routingHint` | 672 |
| `.claude.ai` | `sessionKey` | 194 |
| `.claude.ai` | `sessionKeyLC` | 76 |
| `.claude.ai` | `user-sidebar-visible-on-load` | 67 |
| `api.hcaptcha.com` | `__cflb` | 106 |
| `api.hcaptcha.com` | `hmt_id` | 99 |

## 29 Dec 2026 profile (`AppData\Local\Claude-3p\Network\Cookies`)

0 rows.

Attribution of `_fbp` (Meta Pixel), `ajs_anonymous_id` (Segment), and `_dd_s_v2` (Datadog RUM) is `inferred` from their standard cookie names. No `_sift` cookie was present in these databases; Sift's `S` and `uu` values were carried in the beacon query string and local client state.
