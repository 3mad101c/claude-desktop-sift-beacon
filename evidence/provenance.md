# Provenance and local paths

All hashes were computed with `Get-FileHash -Algorithm SHA256` (PowerShell 5.1) or Python `hashlib.sha256` on the analyst machine, 31 Dec 2026.

## Installed package

```text
C:\Program Files\WindowsApps\Claude_20.3155.2.0_x64__pzs8sxrjxfjjc\
  app\claude.exe                   251,089,232  42bafd11c5daa11ce66423643de4a9debc6c983b8b4be880b030615a1b758bf0
  app\resources\app.asar           155,520,904  3e17e6e6e17383b36331dfbb7bee29ac28909b12e7c70a70be85f55a39d1df12
  app\resources\ion-dist.asar      186,141,369  89566774c8b0ef89cde2a8d37f8e95672ce6ef09e20ee206eac4c4ac82968024
```

`Get-AppxPackage -Name Claude` returned `Version 20.3155.2.0`, `Publisher CN="Anthropic, PBC"`, `SignatureKind Developer`, `InstallLocation` as above.

## Cache entries (13 Dec 2026 profile)

```text
C:\Users\amr01\AppData\Roaming\Claude\Cache\Cache_Data\
  2eec6ef89c029356_0   6,338    a2b449a16a3dee509dcacc04a7ab72c0129f3e423b1cb255e35073c2da496ec9  GIF beacon
  d39307564edab8c6_0  25,404    e9876fbbf590750ba0080f801be4a628be0b828593108e3a99ac41495d82c307  s-122.js (gzip at 0x43)
  d68dc40f01a6b05f_0   4,315    cea42aff12476141ca60d961aaf323d8def6cbf491e3c6d7c539482cc86fb1c1  sift-BWhdm2YU.js
```

Decompressed `s-122.js`: 58,420 bytes, SHA-256 `6c29720ae17cb55028e53b7e2805aed6f02d2d40e8e5735b9fcf307df7f98d9a`.

## Extraction commands

```powershell
asar extract "C:\Program Files\WindowsApps\Claude_20.3155.2.0_x64__pzs8sxrjxfjjc\app\resources\app.asar" <outdir>
```

```python
import zlib
d = open(r"...\Cache_Data\d39307564edab8c6_0", "rb").read()
js = zlib.decompressobj(16 + zlib.MAX_WBITS).decompress(d[0x43:])
open("s-122.js", "wb").write(js)
```

No binary in the installed package was executed. Cache files, cookies, and settings were copied or read in place. The published repository contains only sanitized strings and short code excerpts.
