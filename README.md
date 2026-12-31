# Claude Desktop: the Sift fingerprint beacon

Static reverse-engineering writeup of a third-party browser fingerprinting beacon observed in Claude Desktop's local web cache on a Windows machine.

The cached artifacts show Claude Desktop loading Sift's `s-122.js` through `assets-proxy.anthropic.com`, then sending a 1x1 GIF GET to `s-cdn.anthropic.com` with 77 browser and device fingerprint fields. The request uses `new Image(1,1)` and does not appear under the Fetch/XHR filter in DevTools. On signed-in pages, an additional `ui` field carries the Claude account ID, for 78 fields total.

Start with [VULNERABILITIES.md](VULNERABILITIES.md) for the security findings and attack surface.
Start with [MASTER-REPORT.md](MASTER-REPORT.md) for the consolidated values, code, hashes, and conclusions.
Read [CODE-REPORT.md](CODE-REPORT.md) for the code-level RE pass: Go module topology of the native helpers, PE structure, ASAR integrity contradiction, 1,738 API routes, 1,061 flags, and Bun AOT telemetry strings.
Read [BLOODCRAFT-AUDIT.md](BLOODCRAFT-AUDIT.md) for the BloodCraft Anything v5.0 CPU/SIGILL blocker and the source-faithful equivalent audit of its YARA-lite and CWE sink rules.
Read [DISCLOSURE.md](DISCLOSURE.md) for the full evidence chain, code excerpts from `s-122.js`, the field map, and reproduction steps.
Read [DEEP-FINDINGS.md](DEEP-FINDINGS.md) for the second pass: the `_setUserId` / `_setSessionId` wiring, the `CoworkVMService` LocalSystem service, the in-VM MITM proxy, the persistent `anthropic-device-id`, and the 13,986-token client telemetry dictionary.

All device-specific values (session IDs, UUIDs, fingerprint hashes, timezone, account IDs) are redacted in this repository. Raw cache files stay on the analyst machine.

Evidence files:
- [evidence/beacon-sanitized.txt](evidence/beacon-sanitized.txt)
- [evidence/field-map.md](evidence/field-map.md)
- [evidence/s122-excerpts.md](evidence/s122-excerpts.md)
- [evidence/cookies.md](evidence/cookies.md)
- [evidence/provenance.md](evidence/provenance.md)
