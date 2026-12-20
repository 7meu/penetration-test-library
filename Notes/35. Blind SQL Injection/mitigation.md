# Defending against SQL Injection

## 1. Input Validation and Sanitization

SQL injection happens when developers build dynamic queries from user input that is not properly sanitized. Treat all user input as dangerous, sanitize it, and validate it against an expected form (such as an email) where possible.

---

## 2. Parameterized Queries

Pass the query and the data separately so the engine always knows code from data, regardless of input.

```php
// Vulnerable - user input concatenated into the query
$sql = "SELECT email FROM accounts WHERE username = '" . $_POST['username'] . "'";
$stmt = sqlsrv_query($conn, $sql);
```

```php
// Secure - parameterized
$sql = "SELECT email FROM accounts WHERE username = ?";
$stmt = sqlsrv_query($conn, $sql, array($_POST['username']));
```

Also sanitize or filter data on output, especially user-generated data, to prevent second-order SQLi that fires when stored data is later used in a query.

---

## 3. MSSQL-Specific Precautions

Do not run queries as sysadmin. Never use sa, use an account with the fewest privileges possible. Any extra privilege (file read, xp_cmdshell, xp_dirtree) will be abused once an injection is found.

Disable dangerous functions for users that do not need them. For example, revoke execution of xp_dirtree (used to leak NetNTLM hashes) for the public role.

```sql
REVOKE EXECUTE ON xp_dirtree TO public
```

Do not fully disable such functions, as the server itself may use them. Restrict them per-user instead.
