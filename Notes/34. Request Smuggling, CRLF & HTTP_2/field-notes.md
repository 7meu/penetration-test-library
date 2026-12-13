# Field Notes - Desync Debugging

Workflow and traps from grinding these labs; the techniques themselves are in the topic files.

## Chunked framing (the #1 time-sink)

```
<hex-size>\r\n
<exactly hex-size bytes>\r\n   # terminator CRLF, NOT counted
0\r\n
\r\n
```

Hex sizes; **exactly one** CRLF between data and the next size line (any extra blank line must be counted as data). Wrong size or stray blank line -> `400 Malformed chunked body`. Never hand-count - select the bytes in Burp's **Inspector** and read `NN (0xNN)`.

## "Update Content-Length" - on or off?

Ask: is this CL supposed to lie? Obfuscation/desync where the outer CL must be wrong (TE.CL outer, H2.CL `content-length: 0`) -> **off**. A CL that must honestly cover the body (CL.TE outer, a smuggled request you want processed cleanly) -> **on**. A payload can carry two or three lengths doing different jobs - keep them straight.

## Read the error as a map

- `405` on the probe -> junk glued to the next method -> desync confirmed.
- `400 Invalid HTTP request line: '<next req>'` -> smuggle not terminated; add a dangling `Foo:`.
- `400 Malformed chunked body` -> chunk size wrong / stray CRLF.
- `200`/nothing visible -> an oversized-CL smuggle is armed and waiting, not dead.
- empty/garbage to your *own* requests -> your attack loop is hijacking them; stop it.

## Workflow

Prove the primitive small (self-contained exact-CL first), change one variable at a time, and for capture attacks: arm -> stop your own traffic -> read the raw captured bytes -> verify with one clean request.

## Capture-attack specifics

Tune the oversized CL (too big never completes, too small misses the cookie - cycle 250-900). Don't assume the victim's cookie name (grep `Cookie:`/`session`, not your own). Keep a poison pending for the bot (Intruder -> Null payloads -> throttle 1000 ms). CSRF forms need a valid token + your session cookie.

## HTTP/2

Some proxies (Armeria) recompute CL on downgrade, and curl/Burp won't emit a DATA frame contradicting `content-length` - craft raw frames (`hyperframe`+`hpack`): HEADERS with `content-length: 0` and no END_STREAM, then a DATA frame (END_STREAM) holding the smuggled request.
