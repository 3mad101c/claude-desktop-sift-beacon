# Excerpts from `s-122.js`

Source: cache entry `d39307564edab8c6_0`, gzip at offset `0x43`, decompressed with `zlib.decompressobj(16 + zlib.MAX_WBITS)`.
Decompressed size 58,420 bytes, SHA-256 `6c29720ae17cb55028e53b7e2805aed6f02d2d40e8e5735b9fcf307df7f98d9a`.
The file has 56 lines. Line numbers and character offsets below refer to the decompressed file. Short excerpts are quoted for analysis; the whole third-party file is not redistributed here.

## License header (lines 1 to 21)

```text
Includes code from: Crypto-js (MIT)
Includes code from: https://github.com/Valve/fingerprintjs2 (MIT)
Includes code from: https://github.com/fingerprintjs/fingerprintjs/tree/v3 (MIT)
Includes code from: https://github.com/Joe12387/detectIncognito (MIT)
```

## Line 25, char ~13313: component to `f*` key map (`$`)

```js
return{fph:t,fsh:e.screenResolution.value[1],fsw:n,fcd:e.colorDepth.value,fp:e.platform.value,ftp:e.touchSupport.value.maxTouchPoints,fhc:e.hardwareConcurrency.value,fss:e.sessionStorage.value,fls:e.localStorage.value,fin:e.indexedDB.value,fcp:q(e.cpuClass.value),fvch:V(e.videoCard.value),fad:e.audio.value,fdm:e.deviceMemory.value,fvf:e.vendorFlavors.value,fcg:e.colorGamut.value,fic:e.invertedColors.value,ffc:e.forcedColors.value,fm:e.monochrome.value,fc:e.contrast.value,frm:e.reducedMotion.value,fhdr:e.hdr.value,fmf:V(e.math.value),fa:e.architecture.value,fte:e.touchSupport.value.touchEvent,fts:e.touchSupport.value.touchStart,fce:e.cookiesEnabled.value,fpdf:e.pdfViewerEnabled.value,fl:V(e.languages.value),ft:e.timezone.value,pfe:(Object.values(e)||[]).reduce((function(e,t){return e+t.duration}),0)}
```

## Line 25, char ~13900: legacy key map (`K`)

```js
return{bk:e.beaconKey_,tm:e.time_,r:e.random_,v:e.version_,cs:e.characterSet_,h:e.hostName_,l:e.language_,P:e.partnerUserId_,S:e.sessionId_,ui:e.userId_,uu:e.userUuid_,t:e.title_,u:e.url_,rf:e.referrer_,ua:e.userAgent_,nm:e.numMimeTypes_,mh:e.mimeTypesHash_,np:e.numPlugins_,ph:e.pluginsHash_,sh:e.screenHeight_,sw:e.screenWidth_,cd:e.colorDepth_,p:e.platform_,to:e.timezoneOffset_,d:e.dstOffset_,ce:e.cookieEnabled_,dt:e.doNotTrack_,tp:e.maxTouchPoints_,ol:e.online_,pr:e.product_,ps:e.productSub_,vd:e.vendor_,hc:e.hardwareConcurrency_,je:e.javaEnabled_,ss:e.sessionStorage_,ls:e.localStorage_,in:e.indexedDB_,db:e.openDB_,cp:e.cpuClass_,tl:e.tamperedLanguage_,tr:e.tamperedResolution_,ts:e.tamperedOS_,tb:e.tamperedBrowser_,ab:e.adBlock_,cf:e.canvasFingerprint_,pri:e.priority_,sri:"1",pf:e.duration_,inc:e.isPrivate_,bn:e.browserName_,ow:e.outerWidth_,oh:e.outerHeight_,wd:e.webdriver_,npe:e.notificationPermission_}
```

## Line 25, char ~20990: audio fingerprint (`Ae.audio`)

```js
var t=window,n=t.OfflineAudioContext||t.webkitOfflineAudioContext;if(!n)return-2;...var r=new n(1,5e3,44100),o=r.createOscillator();o.type="triangle",o.frequency.value=1e4;var i=r.createDynamicsCompressor();i.threshold.value=-50,i.knee.value=40,i.ratio.value=12,i.attack.value=0,i.release.value=.25,o.connect(i),i.connect(r.destination),o.start(0);
```

## Line 56, char ~8130: canvas fingerprint

```js
var n=document.createElement("canvas");if(!(!n.getContext||!n.getContext("2d"))){n.width=2e3,n.height=200,n.style.display="inline";var r=n.getContext("2d");return r.rect(0,0,10,10),r.rect(2,2,6,6),r.fillStyle="#f60",r.fillRect(125,1,62,20),r.fillStyle="#069",r.font="11pt Arial",r.fillText("Cwm fjordbank...
```

## Line 56, char ~12977: URL and referrer redaction

```js
n.url_=Ye(Ze(H.location.href,t),o),n.hostName_=Ye(H.location.hostname,o)
```

`Ze` strips configured query parameters before hashing the URL with `Ye`, so tokenized URLs are shortened before transmission.

## Line 56, char ~14087: beacon assembly (`rt`)

```js
o={random_:Math.ceil(1e9*Math.random()),version_:"122",beaconKey_:t.beaconToken},
i=(Object.values(r)||[]).reduce((function(e,t){return nt(nt({},e),(null==t?void 0:t.value)||{})}),o),
a=(Object.values(r)||[]).reduce((function(e,t){return e+t.duration}),0),
i.duration_=a,
!i.sessionId_&&i.userUuid_&&(i.sessionId_=L(i.userUuid_)),
e.abrupt("return",K(i))
```

## Line 56, char ~15442: image beacon (`ct`)

```js
var ct=function(e,t){var n=new Image(1,1);n.onload=function(){n.onload=null,n.onerror=null},n.onerror=function(){n.onload=null,n.onerror=null};var r=Math.ceil(1e6*Math.random()).toString();n.src="https://"+t+"/images/"+r+".gif?"+e};
```

## Line 56, char ~16580: serialization and send

```js
l=Xe(s),(d=Xe(f))&&(l+="&"+d),ct(l+="&z=z",i.trackerUrl)
```

`Xe` (line 56, char ~12900):

```js
Xe=function(e){var t="",n=0;for(var r in e)if(e.hasOwnProperty(r)){var o=e[r];null!=o&&"undefined"!==o&&"null"!==o&&(n>0&&(t+="&"),t+=r+"="+o,n++)}return t}
```

## Line 56, char ~17067: default tracker and configuration API (`vt`)

```js
var vt=function(){var e={highPriority:!1,trackerUrl:"hexagon-analytics.com"},t={_setAccount:function(t){e.beaconToken=t},_setUserId:function(t){e.userId=t},_setPartnerUserId:function(t){e.partnerUserId=t},_setSessionId:function(t){e.sessionId=t},_setRedactedQueryParams:function(t){e.redactedQueryParams=[].concat(t)},_setTrackerUrl:function(t){e...}
```
