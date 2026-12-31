# Field map: 78 Sift beacon parameters

`observed` values come from the 77-field beacon on `https://claude.ai/login` (13 Dec 2026 02:05:22 GMT). `ui` is `inferred` for signed-in pages from `K` mapping `e.userId_` and from the independent 78-field report.

| # | Key | Meaning | Source in `s-122.js` | Observed value |
|---|---|---|---|---|
| 1 | `bk` | Sift beacon key (public site config, 99dfa2e716) | K() | 99dfa2e716 |
| 2 | `r` | random integer from rt() | rt() | <redacted> (id) |
| 3 | `v` | script version, 122 | K() | 122 |
| 4 | `cs` | document characterSet | K() | UTF-8 |
| 5 | `h` | document hostname | K() | claude.ai |
| 6 | `l` | navigator language | K() | en-US |
| 7 | `S` | Sift session ID (hashed from userUuid when absent) | K() | <redacted> (id) |
| 8 | `ui` | Claude account ID (userIdSignal; absent on /login) | K() | not present on /login (signed-in: Claude account ID) |
| 9 | `uu` | Sift user UUID (cookie based) | K() | <redacted> (uuid) |
| 10 | `t` | page title (truncated and redacted) | K() | Sign in or create an account | Claude.ai |
| 11 | `u` | page URL (query params redacted) | K() | https://claude.ai/login |
| 12 | `ua` | user agent (Claude/Electron/MSIX build) | K() | Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Claude/19.9903.1 Chrome/156.0.8078.129 Electron/45.7.0 Safari/537.36 MSIX |
| 13 | `nm` | number of MIME types | K() | 2 |
| 14 | `mh` | MIME types hash | K() | <redacted> (hex) |
| 15 | `np` | number of plugins | K() | 5 |
| 16 | `ph` | plugins hash | K() | <redacted> (hex) |
| 17 | `sh` | screen height | K() | 768 |
| 18 | `sw` | screen width | K() | 1366 |
| 19 | `cd` | color depth | K() | 24 |
| 20 | `p` | platform | K() | Win32 |
| 21 | `to` | timezone offset in minutes (-120) | K() | -120 |
| 22 | `d` | daylight saving offset (60) | K() | 60 |
| 23 | `ce` | cookies enabled | K() | true |
| 24 | `tp` | max touch points | K() | 0 |
| 25 | `ol` | online status | K() | true |
| 26 | `pr` | navigator product | K() | Gecko |
| 27 | `ps` | product subversion | K() | 20030107 |
| 28 | `vd` | navigator vendor | K() | Google Inc. |
| 29 | `hc` | hardware concurrency (logical CPU count) | K() | 4 |
| 30 | `je` | Java enabled | K() | false |
| 31 | `ss` | sessionStorage available | K() | true |
| 32 | `ls` | localStorage available | K() | true |
| 33 | `in` | indexedDB available | K() | true |
| 34 | `db` | openDatabase available | K() | false |
| 35 | `tl` | tampered language check | K() | false |
| 36 | `tr` | tampered resolution check | K() | false |
| 37 | `ts` | tampered OS check | K() | false |
| 38 | `tb` | tampered browser check | K() | false |
| 39 | `ab` | ad blocker check | K() | false |
| 40 | `cf` | canvas fingerprint hash (fingerprintjs2 2000x200 test) | K() | <redacted> (hex) |
| 41 | `sri` | fixed flag 1 | K() | 1 |
| 42 | `pf` | collection duration in ms | K() | 312 |
| 43 | `inc` | incognito / private browsing check (detectIncognito) | K() | false |
| 44 | `bn` | browser name | K() | Chrome |
| 45 | `ow` | outer window width | K() | 616 |
| 46 | `oh` | outer window height | K() | 608 |
| 47 | `wd` | navigator.webdriver flag | K() | false |
| 48 | `npe` | notification permission | K() | granted |
| 49 | `fph` | plugin names hash | $() | <redacted> (hex) |
| 50 | `fsh` | screen height (repeat signal) | $() | 1366 |
| 51 | `fsw` | screen width (repeat signal) | $() | 768 |
| 52 | `fcd` | color depth (repeat signal) | $() | 24 |
| 53 | `fp` | platform (repeat signal) | $() | Win32 |
| 54 | `ftp` | max touch points (repeat signal) | $() | 0 |
| 55 | `fhc` | logical CPU count (repeat signal) | $() | 4 |
| 56 | `fss` | sessionStorage (repeat signal) | $() | true |
| 57 | `fls` | localStorage (repeat signal) | $() | true |
| 58 | `fin` | indexedDB (repeat signal) | $() | true |
| 59 | `fvch` | video card / WebGL GPU hash | $() | <redacted> (hex) |
| 60 | `fad` | audio fingerprint (OfflineAudioContext oscillator + compressor) | $() | <redacted> (float) |
| 61 | `fdm` | device memory (GB) | $() | 8 |
| 62 | `fvf` | vendor flavors | $() | chrome |
| 63 | `fcg` | color gamut | $() | srgb |
| 64 | `ffc` | forced colors | $() | false |
| 65 | `fm` | monochrome depth | $() | 0 |
| 66 | `fc` | contrast preference | $() | 0 |
| 67 | `frm` | reduced motion | $() | true |
| 68 | `fhdr` | HDR support | $() | false |
| 69 | `fmf` | math fingerprint hash | $() | <redacted> (hex) |
| 70 | `fa` | architecture signal | $() | 255 |
| 71 | `fte` | touch event support | $() | false |
| 72 | `fts` | touch start support | $() | false |
| 73 | `fce` | cookies enabled (repeat signal) | $() | true |
| 74 | `fpdf` | PDF viewer enabled | $() | true |
| 75 | `fl` | languages hash | $() | <redacted> (hex) |
| 76 | `ft` | timezone | $() | <redacted> (id) |
| 77 | `pfe` | total fingerprinting time in ms | $() | 29 |
| 78 | `z` | fixed end marker (z=z) | end marker | z=z |
