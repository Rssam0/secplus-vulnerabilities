# secplus-vulnerabilities

Fifth set of Security+ (SY0-701) notes. Vulnerabilities this time: what the different types actually are, and the boring part everyone skips - how you find them, score them and decide what to fix first.

Each vulnerability below is written the same way: what it is, how someone exploits it, what stops it.

One thing I want to keep straight: a vulnerability is the weakness itself. Exposure is whether anyone can actually reach it. A test box with an unpatched service on the internal network has the vulnerability but maybe no exposure. The exam separates these and I used to blur them.

Study notes only. I haven't run scans against real systems, so nothing here is from my own findings.

## files

- `vulns.md` - the vulnerability types, then scanning, CVSS and prioritising

Related: my `web-log-attack-scanner` repo from the scripts week covers spotting SQL injection and traversal attempts in logs. This is the theory behind those patterns.
