# Sift wiring chain (observed, 13 Dec 2026)

## Cached loaders

```text
C:\Users\amr01\AppData\Roaming\Claude\Cache\Cache_Data\
  d68dc40f01a6b05f_0   4,315 B   sha256 cea42aff...
    key: 1/0/https://assets-proxy.anthropic.com/claude-ai/v2/assets/v1/sift-BWhdm2YU.js
    date: Sun, 13 Dec 2026 02:05:20 GMT
    content-encoding: zstd, content-length: 141, last-modified: Fri, 11 Dec 2026 22:02:59 GMT
    zstd at 0x66 -> 166 bytes:
      //# allFunctionsCalledOnLoad
      import{i as e,n as t,r as n,t as r}from"./chunk-BnQ0p3Gt.js";
      export{n as isSiftRumEvent,r as siftAllowed,t as siftUserId,e as startSift};

  1db2c33950c770eb_0   7,213 B
    key: 1/0/https://assets-proxy.anthropic.com/claude-ai/v2/assets/v1/chunk-BnQ0p3Gt.js
    date: Sun, 13 Dec 2026 02:05:21 GMT
    content-encoding: zstd, content-length: 3038, last-modified: Fri, 11 Dec 2026 22:02:07 GMT
    zstd at 0x67 -> 6,794 bytes (SHA-256 5d9... see local notes)

  d39307564edab8c6_0  25,404 B   sha256 e9876fbb...
    key: https://s-cdn.anthropic.com/js/s-122.js
    gzip at 0x43 -> 58,420 bytes, SHA-256 6c29720ae17cb55028e53b7e2805aed6f02d2d40e8e5735b9fcf307df7f98d9a

  2eec6ef89c029356_0   6,338 B   sha256 a2b449a1...
    key: 1/0/https://s-cdn.anthropic.com/images/472893.gif?bk=99dfa2e716&...&z=z
    date: Sun, 13 Dec 2026 02:05:22 GMT
    content-type: image/gif, server: istio-envoy, via: 1.1 google
    TLS: CN=b-0.hexagon-cdn.com, O=Sift Science, Inc.,
         SAN includes s-cdn.anthropic.com, IP 34.54.194.141
```

## `chunk-BnQ0p3Gt.js` function `N` (char ~5578)

```js
function N(e,t="",n=!1,r){
  let{hostname:i,href:c}=new URL(e.location.href);
  if(!j(e,c,t==="")||n||i==="localhost")return;
  addEventListener("pageshow",t=>{"persisted"in t&&t.persisted===!0&&
    (e.sessionStorage.removeItem(_),e.sessionStorage.removeItem(p))});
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
  }).catch(()=>{m&&t===""&&e.rows.span("auth.pinned_script_refused",{})})
}
```

## Query parameter redaction list `o` (char ~380)

```text
q, returnTo, search, invoice, key_search, storage_search, tag_filter,
tag_filter_value, tag_key, principal, path, prompt, attachment,
prefillName, prefillDescription, connectorName, connectorUrl, prompt_url,
hostname, from, redirect_url, freeReturnTo, folder, box, file,
ssh_host, ssh_port, ssh_folder, marketplace, plugin, install_marketplace,
install_plugin, setup_intent_client_secret, payment_intent_client_secret,
code, signup_code, retryPath, ema_org, app_org
```

`s-122.js` line 56 `Ze` strips those parameter names from `location.href` and `referrer` before hashing with `Ye`.

## SRI pinning

`var s="/js/s-122.js"; var c=/sha384-[A-Za-z0-9+/]{64}/g;`
`l(r)` extracts the SHA-384 string from `r`; when present, `h=s` and `loadScript` receives the integrity attribute.

## Limits

`beaconKey`, `cdnHost`, `startSift`, `siftAllowed`, `siftUserId`, and `isSiftRumEvent` return zero hits in every local cache and in `app.asar`. Their values and the module defining them come from remote assets loaded at runtime. `unknown` from local static evidence alone.
