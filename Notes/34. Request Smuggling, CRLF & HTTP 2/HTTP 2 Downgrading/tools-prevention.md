# HTTP/2 Downgrading - Tools & Prevention

## CL.0 scan (HTTP Request Smuggler, Burp BApp)

Send an H2 request to Repeater, right-click -> **Extensions -> HTTP Request Smuggler -> CL.0** -> Enter; read **Extensions -> Installed -> HTTP Request Smuggler -> Output** for `CL.0 desync` hits. Verify manually: smuggle a `POST ... Content-Length: 0` (expect 200) then probe `GET ... HTTP/2` on a group - a **405** on the probe confirms it. Use separate TCP connections to prove cross-user impact. Raw-frame crafting when the GUI can't help: see [downgrading.md](downgrading.md).

## Prevention

Prefer end-to-end HTTP/2 (don't downgrade to HTTP/1.1 at the back-end). On rewrite, enforce: `content-length` equals the real DATA length, reject any `transfer-encoding`, and reject CR/LF/NUL in field names, values, and pseudo-headers (RFC 9113 §8.2.1). Keep the proxy patched. (Beware copy-paste configs - `http2_push_preload` is about server push, not the back-end hop; an ALPN check on the client side says nothing about the back-end protocol.)
