# vulnerabilities

## the types

### buffer overflow / memory injection

**what it is:** a program writes more data into a memory buffer than it can hold, and the extra spills into adjacent memory. Memory injection is the broader idea - getting your own code or pointers into another process's memory.
**how it's exploited:** overwrite the return address so the program jumps to the attacker's code instead of where it was going. Historically how a lot of remote code execution worked.
**what stops it:** bounds checking in code, ASLR (randomises where things sit in memory so you can't aim at a fixed address), DEP / non-executable memory, and using languages that don't let you do this by accident.

### race condition (TOCTOU)

**what it is:** the program checks something, then acts on it, and in the gap between the check and the action the situation changes. Time-of-check to time-of-use.
**how it's exploited:** swap the file or the value in that tiny gap. Classic example is a program that checks permissions on a file then opens it - swap a symlink in between and it opens something else with its own privileges.
**what stops it:** locking, doing the check and the action as one atomic step, and not trusting a path you resolved earlier.

### malicious update

**what it is:** the update mechanism itself is the attack. Either the vendor's pipeline is compromised or an attacker gets a foothold that lets them push a "patch".
**how it's exploited:** users install it because it comes from a trusted source. Supply chain attacks often land here.
**what stops it:** code signing on updates, verifying signatures, staged rollouts, and monitoring for updates arriving from odd places.

### SQL injection

**what it is:** user input gets concatenated into a database query, so the input becomes part of the code.
**how it's exploited:** `' OR '1'='1` in a login box, or `UNION SELECT` to pull other tables out. In my log-scanner repo those exact strings are what the signature list looks for.
**what stops it:** parameterised queries / prepared statements (the real fix), input validation, least privilege on the database account, and a WAF as a backstop, not the fix.

### cross-site scripting (XSS)

**what it is:** the app takes input and puts it into a page without escaping it, so attacker JavaScript runs in someone else's browser.
**how it's exploited:** stored XSS sits in a comment field and fires for every visitor. Reflected XSS comes back in a link you're tricked into clicking. The script can steal session cookies or act as the user.
**what stops it:** output encoding/escaping, Content Security Policy, HttpOnly cookies so scripts can't read them, and validating input server-side.

XSS vs **CSRF** - I mix these up. XSS is injecting script into the site. CSRF is tricking a logged-in user's browser into sending a request they didn't mean to (the site trusts the browser, so the request goes through). CSRF is stopped by anti-CSRF tokens and SameSite cookies, not by escaping output.

### directory traversal

**what it is:** the app builds a file path from user input and doesn't stop `../`.
**how it's exploited:** `GET /../../../../etc/passwd` walks out of the web root and reads files it shouldn't.
**what stops it:** canonicalise the path and confirm it's still inside the allowed directory, plus a whitelist rather than blacklisting `../`.

### privilege escalation

**what it is:** getting more rights than you were given. **Vertical** is user to admin. **Horizontal** is one normal user reaching another normal user's stuff.
**how it's exploited:** a misconfigured sudo rule, a service running as root that you can influence, an unpatched local exploit, or a file with the wrong owner.
**what stops it:** least privilege, patching, reviewing sudoers and service accounts, and not running things as root because it was quicker.

### zero-day

**what it is:** a vulnerability with no patch available yet. Nobody outside the attackers knows about it, or the vendor knows and hasn't fixed it.
**how it's exploited:** there's no signature and no patch, so the defence is behaviour and compensating controls.
**what stops it:** you can't patch what doesn't exist yet. You lean on segmentation, least privilege, EDR that catches behaviour, and being ready to react fast when the patch lands.

### misconfiguration

**what it is:** nothing is broken, it's just set up badly. Open S3 bucket, default admin password, debug mode left on in production, TLS 1.0 still enabled, an unused service still listening.
**how it's exploited:** found by scanning. This is the most common real-world "vulnerability" and the least glamorous.
**what stops it:** hardened baselines, config scanning, and reviewing what's actually exposed rather than what you think is.

---

## finding them

**credentialed scan** - the scanner logs into the host, so it can see installed packages, registry, missing patches. Much more accurate.
**non-credentialed scan** - the scanner only sees what's exposed on the network. Shows you what an attacker would see, but reports more false positives because it can't confirm versions.

**False positive** - the scanner says vulnerable but it isn't (backported patch, wrong banner). **False negative** - it says clean and it isn't. Both cost you; the false negative is the dangerous one.

## CVSS and prioritising

CVSS gives a score 0-10 for severity, built from things like whether it's remotely reachable, whether it needs authentication, and what it affects. Bands: low, medium, high, critical.

The thing that took me a while: **the score is not the priority**. A critical 9.8 on a box nobody can reach is less urgent than a 6.5 on the internet-facing VPN. Prioritise by exposure, whether it's being exploited in the wild, and what the asset is worth - then the score.

Also: patch management has a rhythm. Test, then roll out, then verify. Emergency patching for the exploited-in-the-wild ones, scheduled cycles for the rest.

## what I'd get wrong in a question

- picking XSS when the question is about CSRF (tokens vs escaping)
- forgetting that a vulnerability with no exposure is still a vulnerability
- treating CVSS as the priority order instead of one input
- assuming a clean scan means clean

## still fuzzy

- the exact CVSS vector string format - I understand the components but not the notation
- where "malicious update" ends and "supply chain" begins as exam terms
