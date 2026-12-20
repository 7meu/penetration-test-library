# Tools & Prevention

## Tools

```sh
git clone https://github.com/defparam/smuggler.git
python3 smuggler/smuggler.py -u https://target.htb/   # CL.TE / TE.CL / TE.TE detection
```

**HTTP Request Smuggler** (Burp BApp) - "Smuggle probe/attack" and CL.0 / HTTP/2 scans. Right-click -> Extensions -> HTTP Request Smuggler; results under Extensions -> Installed -> … -> Output.

**Burp Repeater** settings for every desync: uncheck **Update Content-Length**, turn **Normalize HTTP/1 line endings** off, size chunks via the **Inspector** (`NN (0xNN)`), send tabs as a **single-connection group**.

**CL.0** - server ignores `Content-Length` on some endpoints; a probe returning **405** confirms it.

## Prevention

Normalise requests at the front-end: reject anything carrying both CL and TE, or a malformed/duplicated/obfuscated `Transfer-Encoding` (only exact `chunked` allowed). Prefer end-to-end HTTP/2, avoid reusing back-end connections across clients, and keep proxy/LB software patched.
