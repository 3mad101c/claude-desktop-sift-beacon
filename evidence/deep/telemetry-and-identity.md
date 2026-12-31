# Telemetry dictionary and persistent device identity

## `anthropic-device-id`

`app.asar/.vite/build/index.chunk-f5dm9mwu.js`, around char 1,409,667:

```js
var pp=e=>Xkt?.(e)??!1,Qkt="00000000-0000-0000-0000-000000000000",$kt,eAt=!0;
function mp(){return $kt??=oAt()}
function tAt(){return mp(),eAt}
var nAt=/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/i;
function rAt(e){let t=Buffer.from(e,"base64").toString("utf-8").trim();return nAt.test(t)?t:void 0}
function iAt(e){return rAt(a.default.readFileSync(e,"utf-8"))}
function aAt(e,t){a.default.writeFileSync(e,Buffer.from(t,"utf-8").toString("base64"),{mode:384,flag:"wx"})}
function oAt(){try{let e=n.default.resolve(u.app.getPath("userData"),p4e);
  try{let t=iAt(e);if(t!==void 0)return t;
      let n=a.default.lstatSync(e);
      if(!n.isFile()||n.nlink>1)throw Error("ant-did is not a plain file");
      a.default.rmSync(e)}catch(e){if(e?.code!=="ENOENT")throw e}
  let t=(0,v.randomUUID)(); ...
```

Around char 1,559,596, GrowthBook fetch:

```js
n=await u.net.fetch(t,{headers:{...i,...tAt()&&{"anthropic-device-id":Xpe(mp())},
  ...r?.etag&&{"if-none-match":r.etag}},cache:"no-store",signal:AbortSignal.timeout(eXt)})
```

`AppData\Roaming\Claude\ant-did` (48 bytes) is base64 of a UUID. `Xpe` strips non-printable characters.

## WMI hardware query

`app.asar/.vite/build/index.pre.js`, char 280,045:

```js
var gb={screen:!0,deviceModelManufacturer:!1};
function _b(){return new Promise((e=>{try{
  (0,S.exec)('powershell -NoProfile "Get-CimInstance -ClassName Win32_ComputerSystem | ConvertTo-Json"',
  ((t,n)=>{t&&e({});try{let t=JSON.parse(n);if(t.Manufacturer||t.Model){
    e({manufacturer:t.Manufacturer,model:t.Model});return}}catch{}e({})}))
}catch{e({})}}))}
```

`deviceModelManufacturer` defaults to `false`.

## Telemetry property catalog

`app.asar/.vite/build/index.chunk-f5dm9mwu.js` line 14: 13,986 distinct lowercase tokens. Examples:

- `device_id_kind`, `device_id_source`, `session_device_binding_lost`, `device_platform`, `host_hash`, `hostname`, `os_build`, `gpu_device_id`, `gpu_driver_version`, `host_memory_gb`
- `credential_kind`, `bearer_token_type`, `auth_method`, `account_uuid`, `org_id`, `oauth_token`, `aws_access_key_id`
- `prompt`, `file_path`, `file_name`, `read_file`, `clipboard`, `command`, `bash_command`, `crashed_url`, `session_digest`
- `chicago`, `chicago_config`, `chicago_enabled_from`, `computer_app_screenshot`, `computer_read_clipboard`, `computer_write_clipboard`, `screen_read`, `capture_path`

## Chicago / computer use

`Claude-3p\logs\main.log` (37 identical GrowthBook evaluations on 13 Dec 2026):

```text
[chicago] GrowthBook chicago_config: raw=undefined enabled=false
allowedByDeviceManagement=true recordingAllowedByDeviceManagement=true
subGates={"pixelValidation":false,"clipboardPasteMultiline":true,
"mouseAnimation":true,"hideBeforeAction":true,"autoTargetDisplay":true,
"clipboardGuard":true,"maskFailClosed":true,"adaptiveResolution":true,
"heldButtonAllowlist":true,"menuBarNeedsFullTier":true,
"menuBarTakesClicksOnly":true,"win32MenuNeedsFullTier":true,
"consoleWindowGuard":true,"focusCheckedAtTheKey":true}
coordMode=pixels dispatchTtlMs=1800000 appScoped=false
```

## Claude Code string table

`C:\Users\amr01\.local\bin\claude.exe` (2.1.358, SHA-256 `3aa9da63...`): 3,647 hits matching `tengu_[a-z0-9_]{3,}`, 3,627 distinct strings. Many are concatenated AOT string-table fragments rather than clean event names. Example clean identifiers: `tengu_hover_rest`, `tengu_feedback_survey_event`, `tengu_agent_tool_selected`, `tengu_message_rated`, `tengu_tool_cpu_by_phase`, `tengu_windows_credman`.

## Datadog in gateway mode

`Claude-3p\logs\custom3p-setup.log` (9 entries, 13-25 Dec 2026):

```text
[warn] Datadog Browser SDK: No storage available for session. We will not send any data.
```
