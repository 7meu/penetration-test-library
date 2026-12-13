# CRLF Injection - Prevention

- Decode first, then **strip/reject CR and LF** (and encoded forms `%0d`/`%0a`) from any input reaching a header, log line, or email.
- Don't build headers/logs/emails by concatenating input - use framework APIs (modern servers reject CR/LF in header values).
- Allowlist reflected values (a redirect `target` should match known URLs, not echo input).
- Encode on output (URL-encode in headers, HTML-encode in bodies); validate email addresses strictly.
- Log structured (JSON) or escape newlines so an injected `\n` can't forge a record.
