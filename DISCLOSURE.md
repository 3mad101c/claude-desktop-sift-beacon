# Claude Desktop and the Sift fingerprint beacon

Analyst machine: Windows 11, x64, Claude Desktop MSIX 19.9903.1 (cache captured 13 Dec 2026) and 20.3155.2 (installed package inspected 29 to 31 Dec 2026). Method: read-only static analysis of extracted Electron archives and Chromium cache files. No analysed binary was executed. Every claim below carries `observed`, `inferred`, or `unknown`.

## What happened

Claude Desktop's renderer is a Chromium web client. On 13 Dec 2026 at 02:05:20 GMT, two seconds after first launch, it fetched a 141-byte script from `https://assets-proxy.anthropic.com/claude-ai/v2/assets/v1/sift-BWhdm2YU.js`. That script loads Sift's fingerprinting snippet, `https://s-cdn.anthropic.com/js/s-122.js`. Two seconds later, at 02:05:22 GMT, the client sent a GET to `https://s-cdn.anthropic.com/images/472893.gif` with 77 query parameters containing browser and device fingerprint signals. The cached HTTP response for that GIF includes a TLS certificate whose organization is `Sift Science, Inc.` and whose subject alternative names include `s-cdn.anthropic.com`.

The request is an `HTMLImageElement` load created with `new Image(1,1)`. It is a GET for a 1x1 GIF, not a `fetch` or `XMLHttpRequest` call, so the Fetch/XHR filter in Chromium DevTools does not list it. The response is a 1x1 pixel; the data leaves in the query string.

On a signed-in page, the beacon also carries `ui`, the Claude account ID. That gives 78 fields, matching the independent cache audit published by @afathykhalid on 10 Dec 2026. The capture on this machine was taken on `https://claude.ai/login`, where `ui` is absent, hence 77 fields.

## Target inventory

| Artifact | Size | SHA-256 |
|---|---|---|
| `app\claude.exe` | 251,089,232 | `42bafd11c5daa11ce66423643de4a9debc6c983b8b4be880b030615a1b758bf0` |
| `app\resources\app.asar` | 155,520,904 | `3e17e6e6e17383b36331dfbb7bee29ac28909b12e7c70a70be85f55a39d1df12` |
| `app\resources\ion-dist.asar` | 186,141,369 | `89566774c8b0ef89cde2a8d37f8e95672ce6ef09e20ee206eac4c4ac82968024` |
| Cache entry, GIF beacon | 6,338 | `a2b449a16a3dee509dcacc04a7ab72c0129f3e423b1cb255e35073c2da496ec9` |
| Cache entry, `s-122.js` | 25,404 | `e9876fbbf590750ba0080f801be4a628be0b828593108e3a99ac41495d82c307` |
| Cache entry, `sift-BWhdm2YU.js` | 4,315 | `cea42aff12476141ca60d961aaf323d8def6cbf491e3c6d7c539482cc86fb1c1` |
| Decompressed `s-122.js` | 58,420 | `6c29720ae17cb55028e53b7e2805aed6f02d2d40e8e5735b9fcf307df7f98d9a` |

The MSIX package is signed by `CN="Anthropic, PBC"`. Its manifest declares `runFullTrust`, `localSystemServices`, `packagedServices`, `unvirtualizedResources`, and `internetClient`. The app entry point is `app\Claude.exe` with `Windows.FullTrustApplication`.

## Evidence chain

### 1. Anthropic serves the Sift loader

Cache entry `d68dc40f01a6b05f_0` holds the key `1/0/https://assets-proxy.anthropic.com/claude-ai/v2/assets/v1/sift-BWhdm2YU.js` and these response headers:

```http
HTTP/1.1 200
date: Sun, 13 Dec 2026 02:05:20 GMT
content-type: text/javascript; charset=utf-8
content-length: 141
content-encoding: zstd
last-modified: Fri, 11 Dec 2026 22:02:59 GMT
server: cloudflare
cache-control: public,max-age=31536000,immutable,no-transform
```

`observed`: the loader was served from Anthropic's own asset proxy, with a last-modified date of 11 Dec 2026, two days before the independently reported 10 Dec beacon window and consistent with it.

### 2. Sift's script is fetched from `s-cdn.anthropic.com`

Cache entry `d39307564edab8c6_0` holds `https://s-cdn.anthropic.com/js/s-122.js` as a gzip stream at file offset `0x43`. Decompressing with `zlib.decompressobj(16 + zlib.MAX_WBITS)` produces 58,420 bytes of JavaScript. Response headers:

```http
HTTP/1.1 200
x-goog-generation: 1794390328042202
x-goog-stored-content-encoding: gzip
content-encoding: gzip
content-length: 19837
server: UploadServer
date: Sat, 12 Dec 2026 15:18:57 GMT
last-modified: Wed, 11 Nov 2026 09:45:28 GMT
content-type: text/javascript
cache-control: public,max-age=3600,no-transform
```

The first 21 lines attribute code to Crypto-js, `fingerprintjs2`, `fingerprintjs` v3, and `detectIncognito`, all MIT licensed. The `version_` field inside the script is `"122"`, matching the `/js/s-122.js` path.

### 3. The beacon itself

Cache entry `2eec6ef89c029356_0` holds the full request URL at offset `0x18` and the response headers at `0x55e`:

```http
HTTP/1.1 200
date: Sun, 13 Dec 2026 02:05:22 GMT
x-content-type-options: nosniff
cache-control: private, no-cache, no-cache=Set-Cookie, proxy-revalidate
pragma: no-cache
expires: Thu, 01 Jan 1970 00:00:00 GMT
content-type: image/gif
x-envoy-upstream-service-time: 1
server: istio-envoy
via: 1.1 google
```

The URL starts with `https://s-cdn.anthropic.com/images/472893.gif?bk=99dfa2e716&r=` and ends with `&pfe=29&z=z`, followed by the literal GIF header `GIF89a`. The sanitized URL and all 77 field names are in [evidence/beacon-sanitized.txt](evidence/beacon-sanitized.txt); the field map is in [evidence/field-map.md](evidence/field-map.md).

### 4. `s-cdn.anthropic.com` terminates on Sift infrastructure

The same cache entry stores the TLS certificate chain used for the connection. The leaf certificate reads:

```text
Country: US
Organization: Sift Science, Inc.
Locality: San Francisco
State: California
Common Name: b-0.hexagon-cdn.com
```

Its subject alternative name list contains `s-cdn.anthropic.com` alongside other Sift customer CDN hostnames (`sift.opentable.com`, `siftjs.razorpay.com`, `sbc.digitalocean.com`, `beacon.rocketapis.com`, and others). The cached connection metadata records `34.54.194.141`, `h3`, and `b-0.hexagon-cdn.com`. That is `observed`: Anthropic's hostname is served by Sift's hexagon CDN certificate, and the beacon payload is built by Sift's script.

`inferred`: Sift's default tracker URL in the script is `hexagon-analytics.com`; Anthropic overrides it through `_setTrackerUrl("s-cdn.anthropic.com")` so the traffic stays under an Anthropic domain while landing on Sift's CDN.

## Code walkthrough

Line numbers refer to the 58,420-byte decompressed `s-122.js` (SHA-256 `6c2972...`). The file is minified into 56 lines; the fingerprint and beacon logic sits on lines 25 and 56. Full excerpts with character offsets are in [evidence/s122-excerpts.md](evidence/s122-excerpts.md).

### Tracker configuration

Line 56, char ~17067, `vt` object:

```js
var vt=function(){var e={highPriority:!1,trackerUrl:"hexagon-analytics.com"},t={_setAccount:function(t){e.beaconToken=t},_setUserId:function(t){e.userId=t},_setPartnerUserId:function(t){e.partnerUserId=t},_setSessionId:function(t){e.sessionId=t},_setRedactedQueryParams:function(t){e.redactedQueryParams=[].concat(t)},_setTrackerUrl:function(t){e...}
```

`trackerUrl` defaults to Sift's `hexagon-analytics.com`. Anthropic's page calls `_setTrackerUrl` with `s-cdn.anthropic.com` and `_setAccount` with beacon key `99dfa2e716`.

### Signal assembly

Line 56, char ~14087, `rt` builder:

```js
o={random_:Math.ceil(1e9*Math.random()),version_:"122",beaconKey_:t.beaconToken},
i=(Object.values(r)||[]).reduce((function(e,t){return nt(nt({},e),(null==t?void 0:t.value)||{})}),o),
a=(Object.values(r)||[]).reduce((function(e,t){return e+t.duration}),0),
i.duration_=a,
!i.sessionId_&&i.userUuid_&&(i.sessionId_=L(i.userUuid_)),
e.abrupt("return",K(i))
```

Line 25, char ~13000, `$` maps the collected components to `f*` keys:

```js
return{fph:t,fsh:e.screenResolution.value[1],fsw:n,fcd:e.colorDepth.value,fp:e.platform.value,ftp:e.touchSupport.value.maxTouchPoints,fhc:e.hardwareConcurrency.value,fss:e.sessionStorage.value,fls:e.localStorage.value,fin:e.indexedDB.value,fcp:q(e.cpuClass.value),fvch:V(e.videoCard.value),fad:e.audio.value,fdm:e.deviceMemory.value,fvf:e.vendorFlavors.value,fcg:e.colorGamut.value,fic:e.invertedColors.value,ffc:e.forcedColors.value,fm:e.monochrome.value,fc:e.contrast.value,frm:e.reducedMotion.value,fhdr:e.hdr.value,fmf:V(e.math.value),fa:e.architecture.value,fte:e.touchSupport.value.touchEvent,fts:e.touchSupport.value.touchStart,fce:e.cookiesEnabled.value,fpdf:e.pdfViewerEnabled.value,fl:V(e.languages.value),ft:e.timezone.value,pfe:(Object.values(e)||[]).reduce((function(e,t){return e+t.duration}),0)}
```

Line 25, char ~13800, `K` maps legacy keys including `ui` (Claude account ID), `uu` (Sift user UUID), `S` (session ID), `cf` (canvas), `ab` (ad blocker), `inc` (private browsing), and `wd` (WebDriver):

```js
return{bk:e.beaconKey_,tm:e.time_,r:e.random_,v:e.version_,cs:e.characterSet_,h:e.hostName_,l:e.language_,P:e.partnerUserId_,S:e.sessionId_,ui:e.userId_,uu:e.userUuid_,t:e.title_,u:e.url_,rf:e.referrer_,ua:e.userAgent_,nm:e.numMimeTypes_,mh:e.mimeTypesHash_,np:e.numPlugins_,ph:e.pluginsHash_,sh:e.screenHeight_,sw:e.screenWidth_,cd:e.colorDepth_,p:e.platform_,to:e.timezoneOffset_,d:e.dstOffset_,ce:e.cookieEnabled_,dt:e.doNotTrack_,tp:e.maxTouchPoints_,ol:e.online_,pr:e.product_,ps:e.productSub_,vd:e.vendor_,hc:e.hardwareConcurrency_,je:e.javaEnabled_,ss:e.sessionStorage_,ls:e.localStorage_,in:e.indexedDB_,db:e.openDB_,cp:e.cpuClass_,tl:e.tamperedLanguage_,tr:e.tamperedResolution_,ts:e.tamperedOS_,tb:e.tamperedBrowser_,ab:e.adBlock_,cf:e.canvasFingerprint_,pri:e.priority_,sri:"1",pf:e.duration_,inc:e.isPrivate_,bn:e.browserName_,ow:e.outerWidth_,oh:e.outerHeight_,wd:e.webdriver_,npe:e.notificationPermission_}
```

### Hardware and canvas signals

Line 25, char ~20990, `Ae.audio` renders an OfflineAudioContext buffer for `fad`:

```js
var t=window,n=t.OfflineAudioContext||t.webkitOfflineAudioContext;if(!n)return-2;...var r=new n(1,5e3,44100),o=r.createOscillator();o.type="triangle",o.frequency.value=1e4;var i=r.createDynamicsCompressor();i.threshold.value=-50,i.knee.value=40,i.ratio.value=12,i.attack.value=0,i.release.value=.25,o.connect(i),i.connect(r.destination),o.start(0);
```

Line 56, char ~8130, draws the standard fingerprintjs2 canvas test for `cf`:

```js
var n=document.createElement("canvas");...n.width=2e3,n.height=200,...r.fillStyle="#f60",r.fillRect(125,1,62,20),r.fillStyle="#069",r.font="11pt Arial",r.fillText("Cwm fjordbank...
```

`fvch` is hashed from `e.videoCard.value`, derived from WebGL renderer data. `pfe` is the total duration of all fingerprint collectors in milliseconds; the observed value was `29`.

### Serialization and image beacon

Line 56, char ~15442, `ct`:

```js
var ct=function(e,t){var n=new Image(1,1);n.onload=function(){n.onload=null,n.onerror=null},n.onerror=function(){n.onload=null,n.onerror=null};var r=Math.ceil(1e6*Math.random()).toString();n.src="https://"+t+"/images/"+r+".gif?"+e};
```

Line 56, char ~16580, the call site after `Xe` serializes the signal dictionary:

```js
l=Xe(s),(d=Xe(f))&&(l+="&"+d),ct(l+="&z=z",i.trackerUrl)
```

`Xe` iterates own properties and builds `key=value&...`, skipping null and undefined values. That explains why `ui` is absent on the login page and present on signed-in pages. `z=z` is the fixed end marker.

`observed`: the `new Image(1,1)` code, the `Xe` serialization, the 77-field cached URL, and the Dec 13 02:05:22 GMT response headers line up to the same script version (`v=122`) and beacon key (`bk=99dfa2e716`).

## Other third-party identifiers on the same client

Chromium `Cookies` databases from three Claude Desktop profiles (Oct 2026 MSIX virtualized profile, 13 Dec 2026 profile, 29 Dec 2026 profile) contain, among first-party cookies, these third-party tracker identifiers on `.claude.ai`:

- `_fbp`, Meta Pixel
- `ajs_anonymous_id`, Segment / Analytics.js
- `_dd_s_v2`, Datadog RUM session
- `anthropic-device-id`, `activitySessionId`, `__ssid`
- `intercom-device-id-lupk8zyo`, `intercom-session-lupk8zyo` (Oct profile)
- `__stripe_mid`, `__stripe_sid` (Oct profile)
- `__cf_bm`, `cf_clearance`, hcaptcha cookies

Cookie names and hosts are listed in [evidence/cookies.md](evidence/cookies.md). Values were never extracted or published.

The earlier static audit of the same package documented additional telemetry endpoints: Sentry envelopes forwarded to the main process, `https://claude.ai/api/landfill/desktop/v1` crash reports, Datadog RUM at `/api/v2/rum`, product analytics at `/api/event_logging/`, GrowthBook feature flags, and managed toggles `disableEssentialTelemetry` and `disableNonessentialTelemetry` that default to off (telemetry on) when unset.

## Scope and limits

- The captured beacon proves Sift fingerprinting in Claude Desktop 19.9903.1 on 13 Dec 2026. For 20.3155.2 (the MSIX package installed on 29 Dec 2026), the local cache contains no Sift beacon, but `ion-dist.asar` in that same package hard-codes `siftBeaconKey:"99dfa2e716"` and `siftCdnHost:"s-cdn.anthropic.com"` in `assets/v1/shared-0-Daxxal_x.js`. `observed`: the current build ships the Sift configuration. Runtime firing of the beacon in 20.3155.2 was not captured locally.
- On this machine the beacon had 77 fields because it fired on `/login` without a Claude account ID. The 78-field variant with `ui` is reported by @afathykhalid from a signed-in session; the code path that emits `ui` is `K` mapping `e.userId_`, supplied by `userIdSignal`.
- No claim is made about what Anthropic or Sift does with the collected values after receipt. That would require their server-side records.
- Removing the script or blocking the domain is a client-side mitigation, not a disclosure of server-side retention.

## Reproduction

1. Install Claude Desktop MSIX 19.9903.1 or use an archived Chromium cache from a Claude Desktop profile.
2. Inspect `Cache\Cache_Data` for the key `https://s-cdn.anthropic.com/images/` and for `sift-BWhdm2YU.js`.
3. To recover `s-122.js`, locate the cache entry containing `https://s-cdn.anthropic.com/js/s-122.js`, find the gzip header `1f 8b 08`, and decompress from that offset with `zlib.decompressobj(16 + zlib.MAX_WBITS)`.
4. In a running instance, open DevTools, keep the Network filter on **All**, reload, and search for `s-cdn.anthropic.com`. The `images/<digits>.gif` entry is an image request; its Query String Parameters tab shows the field list. Filtering by Fetch/XHR hides it.

## Redaction

The published beacon URL replaces session ID `S`, Sift UUID `uu`, account ID `ui`, all fingerprint hashes, and timezone with `<redacted>`. Beacon key `bk`, script version `v`, host, page path, user agent, and boolean/numeric capability flags are kept because they identify the integration rather than the person. Raw cache files, cookies, and local settings were not copied into this repository.
