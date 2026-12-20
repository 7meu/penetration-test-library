# Identifying Boolean-based SQLi

## 1. Concept

A blind SQL injection returns no query output and no SQL error messages. In the boolean-based variant the application leaks only a binary signal (e.g. status:taken vs status:available, or HTTP 200 vs 500), so data is inferred one yes/no question at a time.

---

## 2. Finding the Injection Point

A common sink is a username availability check that fires an XHR as you type.

```
GET /api/check-username.php?u=<username>
```

A known username such as admin or maria returns status:taken. Supplying a single quote often breaks the query.

```sql
'
```

An Error 500: Internal Server Error in response suggests an SQL injection.

---

## 3. Confirming the Vulnerability

Assuming the back-end query is:

```sql
SELECT Username FROM Users WHERE Username = '<u>'
```

Inject an always-true condition so the row is returned (username reported as taken):

```sql
' or '1'='1
```

If the username is now reported as taken, the input reaches the query. The server only ever responds taken or available, so extraction relies on yes/no questions.
