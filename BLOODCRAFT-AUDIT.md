# BloodCraft Anything v5.0 on this machine: crash evidence and source-faithful equivalent audit

## Why BloodCraft did not run directly

BloodCraft Anything v5.0 is an RE and audit tool installed here, but its binary cannot execute on this CPU:

```text
C:\Users\amr01\AppData\Local\blood-craft-anything\bin\blood-craft-anything.exe
size: 4,958,720
SHA-256: c94b938e30255589e59f9c9d43704646f3493102c945cd685662da2c88b27028
& ... --help  ->  blood crash: exception 0xc000001d pc=0x7ff7532867e2
exit: -1073741795 (0xC000001D, STATUS_ILLEGAL_INSTRUCTION)
```

The host CPU is `Intel(R) Core(TM) i7-2620M` (Sandy Bridge, SSE4.2 and AVX1; no AVX2, BMI1/BMI2, FMA, ADX, or AVX-512). The same SIGILL was previously observed for the Linux build under Kali. `github.com/forgoneops/blood-craft-anything` release `v5.0.0` has **no release assets**, and the `blood` compiler is not installed, so there is no generic build to run or compile locally. `qemu-x86_64` exists in Kali, but it only runs Linux ELF targets and no Linux BloodCraft binary is present on disk.

## What was done instead

The complete `.blood` source is at `D:\tools\blood-craft-anything` (56 modules). `full_audit.blood`, `yara_rules.blood`, and `xref_surface.blood` define a deterministic pipeline:

1. format triage and 32-window Shannon entropy heatmap
2. 18 YARA-lite string and crypto-constant rules (16 strings + AES S-box + SHA-256 H0), capped at the first 16,777,216 bytes
3. 15 CWE attack-surface sinks with the exact weights from `xref_surface.blood` (25 for `gets`, 15 for `strcpy`/`eval(`, 14 for `system`/`child_process`/`dangerouslySetInnerHTML`, etc.), clamped to 100
4. PE protection flags (ASLR, DEP/NX, High Entropy VA, CFG guard, RWX sections)
5. SBOM / Go module inventory covered in [CODE-REPORT.md](CODE-REPORT.md)

That exact rule table and weighting were ported to Python and executed against the Claude Desktop artifacts. Machine-readable output: [evidence/deep/bloodcraft-equivalent-audit.json](evidence/deep/bloodcraft-equivalent-audit.json). This is a source-derived equivalent, not a run of the BloodCraft binary.

## Results

| Target | Entropy | YARA-lite hits | CWE risk | PE protections |
|---|---|---|---|---|
| `claude.exe` (Electron host) | 6.4820 | none | 0 LOW | ASLR, DEP, HighEntropyVA, CFG; 0 RWX sections |
| `cowork-svc.exe` | 6.2477 | `NET_TOR_ONION`, `CRYPTO_AES_SBOX`, `CRYPTO_SHA256_H0` | 55 HIGH | ASLR, DEP, HighEntropyVA; 0 RWX |
| `chrome-native-host.exe` | 6.3580 | `ANTI_IS_DEBUGGER` | 14 LOW | ASLR, DEP, HighEntropyVA; 0 RWX |
| `claude-ssh-proxy.exe` | 6.0823 | none | 43 MEDIUM | ASLR, DEP, HighEntropyVA; 0 RWX |
| `app.asar` | 5.7737 | `SECRET_AWS_KEY`, `SECRET_GH_PAT`, `SECRET_SLACK_BOT`, `NET_TOR_ONION`, `ANTI_LD_PRELOAD`, `EXEC_BIN_SH` | 72 CRITICAL | N/A |
| `ion-dist.asar` | 6.2107 | none | 100 CRITICAL | N/A |
| `s-122.js` | 5.4238 | none | 24 MEDIUM | N/A |
| `claude.exe` (Claude Code 2.1.358) | 6.3844 | none | 14 LOW | ASLR, DEP, HighEntropyVA; 0 RWX |

## False-positive analysis (evidence discipline)

BloodCraft's YARA-lite and sink rules are plain substring checks, so a hit is a triage lead, not a finding:

- `SECRET_AWS_KEY` (`AKIA`) at `app.asar` `0x1063fb` is inside Claude's own secret-detection regex: `fs=["AKIA","ASIA","ABIA","ACCA","A3T[A-Z0-9]"]`. Not a leaked credential.
- `SECRET_GH_PAT` (`ghp_`) at `0x10e109` is the definition `{id:"github-pat",needs:"ghp_",source:"ghp_[0-9a-zA-Z]{36}"}`. Not a leaked credential.
- `SECRET_SLACK_BOT` (`xoxb-`) at `0x10e720` is `{id:"slack-bot-token",needs:"xox",source:"xoxb-[0-9]{10,13}-..."}`. Not a leaked credential.
- CWE sink strings (`gets`, `sprintf`, `system`, `chmod`) in Go binaries come from the Go runtime and linked standard-library string tables, not from proven vulnerable call sites in Anthropic code. `eval(`, `innerHTML`, and `dangerouslySetInnerHTML` in minified web bundles are framework/editor code identifiers.
- `ANTI_IS_DEBUGGER` in `chrome-native-host.exe` is a Windows API string; no anti-debugging behavior was proven from the string alone.

The positive value of this pass is the negative check: none of the audited PE images has RWX sections, all have ASLR and DEP, and the Electron host enables CFG. No unencrypted PEM key, RSA private key, or Stripe live secret key string was found in the first 16 MiB of any target.

## To run BloodCraft natively later

Install a `blood` compiler targeting generic x86-64 (no AVX2/BMI2/ADX), or run on a CPU with the required ISA. No upstream generic asset exists for v5.0.0.
