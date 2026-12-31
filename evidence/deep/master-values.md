# All shipped values and core code excerpts (consolidated)

Every value below is a public client-side value found in `Claude_20.3155.2.0_x64__pzs8sxrjxfjjc` or its cached web assets. No per-user tokens, UUIDs, hashes, or session identifiers are included.

## Config object (`ion-dist.asar/assets/v1/shared-0-Daxxal_x.js`, char ~22039)

```js
segmentApiHost:"a-api.anthropic.com",
siftBeaconKey:"99dfa2e716",
siftCdnHost:"s-cdn.anthropic.com",
hcaptchaPartnerOnboardingSitekey:"094c5ae0-9580-4762-8e94-9c1ef9000b0e",
hcaptchaPartnerBridgeSitekey:"9fdead64-b148-4084-92de-ae10f94e1d0c",
gtagMeasurementId:"AW-16632748715",
gtagMccMeasurementId:"AW-11477462985",
floodlightId:"DC-15684265",
claudeBrowserExtensionId:"fcoeoabgfenejglbffodgkkbkcdhcgfn",
antOnlyClaudeBrowserExtensionId:"dngcpimnedloihjnnfngkgjoidhnaolf",
claudeBrowserExtensionClientId:"dae2cad8-15c5-43d2-9046-fcaecc135fa4",
mcpAppsSandboxProxyUrl:"https://sandbox.claudemcpcontent.com/mcp_apps",
gdriveFrameUrl:"https://gdrive.claudeusercontent.com"
```

Full table of all public config values: [MASTER-REPORT.md](../../MASTER-REPORT.md) section 2.

## Sift loader shim (`sift-BWhdm2YU.js`, 166 bytes after zstd)

```js
//# allFunctionsCalledOnLoad
import{i as e,n as t,r as n,t as r}from"./chunk-BnQ0p3Gt.js";
export{n as isSiftRumEvent,r as siftAllowed,t as siftUserId,e as startSift};
```

## Sift initialization (`chunk-BnQ0p3Gt.js`, char ~5578)

```js
var s="/js/s-122.js";
function N(e,t="",n=!1,r){
  let{hostname:i,href:c}=new URL(e.location.href);
  if(!j(e,c,t==="")||n||i==="localhost")return;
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
}
```

## Sift beacon (`s-122.js`, line 56)

```js
var ct=function(e,t){var n=new Image(1,1);n.onload=function(){n.onload=null,n.onerror=null},
  n.onerror=function(){n.onload=null,n.onerror=null};
  var r=Math.ceil(1e6*Math.random()).toString();
  n.src="https://"+t+"/images/"+r+".gif?"+e};
...
l=Xe(s),(d=Xe(f))&&(l+="&"+d),ct(l+="&z=z",i.trackerUrl)
```

## Sift signal maps (`s-122.js`, line 25)

`$` produces `fph, fsh, fsw, fcd, fp, ftp, fhc, fss, fls, fin, fcp, fvch, fad, fdm, fvf, fcg, fic, ffc, fm, fc, frm, fhdr, fmf, fa, fte, fts, fce, fpdf, fl, ft, pfe`.
`K` produces `bk, tm, r, v, cs, h, l, P, S, ui, uu, t, u, rf, ua, nm, mh, np, ph, sh, sw, cd, p, to, d, ce, dt, tp, ol, pr, ps, vd, hc, je, ss, ls, in, db, cp, tl, tr, ts, tb, ab, cf, pri, sri, pf, inc, bn, ow, oh, wd, npe`.
Verbatim code: [evidence/s122-excerpts.md](../s122-excerpts.md).

## Audio and canvas collectors

```js
var t=window,n=t.OfflineAudioContext||t.webkitOfflineAudioContext;if(!n)return-2;
var r=new n(1,5e3,44100),o=r.createOscillator();o.type="triangle",o.frequency.value=1e4;
var i=r.createDynamicsCompressor();i.threshold.value=-50,i.knee.value=40,
  i.ratio.value=12,i.attack.value=0,i.release.value=.25,
  o.connect(i),i.connect(r.destination),o.start(0);
```

```js
var n=document.createElement("canvas");n.width=2e3,n.height=200;
r.rect(0,0,10,10),r.rect(2,2,6,6),r.fillStyle="#f60",
r.fillRect(125,1,62,20),r.fillStyle="#069",r.font="11pt Arial",
r.fillText("Cwm fjordbank...
```

## Meta Pixel `_fbp` and click attribution (`shared-0-Daxxal_x.js`, char ~268531)

```js
{param:"gclid",cookie:"_gcl_aw",maxAgeSeconds:7776e3},
{param:"fbclid",cookie:"_fbc",maxAgeSeconds:7776e3},
{param:"ttclid",cookie:"_ttclid",maxAgeSeconds:7776e3},
{param:"rdt_cid",cookie:"_rdt_cid",maxAgeSeconds:7776e3}
...
function nBj(){if(Wa.get("_fbp"))return;
  let e=`fb.1.${Date.now()}.${Math.floor(Math.random()*9e16)+1e16}`;
  Wa.set("_fbp",e,{maxAgeSeconds:7776e3})}
function UC(){Ic({analytics:!0,marketing:!1},!1)}
```

## Product analytics payload (`shared-0-Daxxal_x.js`, char ~246610)

```js
function d0_(e){try{return{event_type:"ProductAnalyticsEvent",event_data:{
  event_name:e.eventName,event_id:e.eventId,event_timestamp:e.eventTimestamp,
  account_uuid:e.accountUuid,organization_uuid:e.organizationUuid,
  properties:Object.keys(e.properties).length?JSON.stringify(e.properties):void 0}}}
catch{return[]}}
```

## Segment track (`shared-0-Daxxal_x.js`, char ~278499)

```js
function ZLP(e){
  let{preferences:t,requestSignalsUnknown:n}=Y7(),r=ca("log_segment_events"),
      {account:c,activeOrganization:l}=w_(),d=c?.uuid,f=l?.uuid,p=l?.billing_type;
  ...
  let v=e.strip(g,{account_uuid:s?.uuid??d,organization_uuid:f,billing_type:p,
      surface:i,...e.trackFields(g,_),...IYn(g,e.eventFields),..._});
  ...
  x=()=>(CHp(g),px.track(g,b,y),Promise.resolve())
}
```

## Device ID (`index.chunk-f5dm9mwu.js`, char ~1409667)

```js
function mp(){return $kt??=oAt()}
function tAt(){return mp(),eAt}
function oAt(){
  let e=n.default.resolve(u.app.getPath("userData"),p4e); // ant-did
  try{let t=iAt(e);if(t!==void 0)return t; ...}
  let t=(0,v.randomUUID)(); aAt(e,t); ...
}
...
n=await u.net.fetch(t,{headers:{...i,...tAt()&&{"anthropic-device-id":Xpe(mp())},...}})
```

## WMI hardware probe (`index.pre.js`, char 280045)

```js
var gb={screen:!0,deviceModelManufacturer:!1};
(0,S.exec)('powershell -NoProfile "Get-CimInstance -ClassName Win32_ComputerSystem | ConvertTo-Json"',...)
```

## VM frame telemetry (`ion-dist.asar/frame-shell.html`, char 25781)

```js
fetch("/api/frame/telemetry",{method:"POST",keepalive:!0,
  headers:{"X-Frame-CP":"go","X-Frame-Session-Id":window.__frameSessionId||"",
           "Content-Type":"application/json"},
  body:JSON.stringify({events:[{code:"entry-load",detail:...,buildSha:n?n.content:null}]})})
```
