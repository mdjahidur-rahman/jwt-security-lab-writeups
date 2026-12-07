# Challenge 9 — Key ID SQL Injection (kid)

## The idea

The server looks up the verification key in a database, using the `kid`
from the token header. The safe way is a parameterized query, where the
`kid` value is treated as pure data. Here the server builds the query by
pasting the `kid` straight into the SQL string — so the `kid` becomes part
of the SQL code, and you control it.

## Steps

1. Log in and copy the token. The header says HS256 and the `kid` is
   `corp-key-2026`.
2. Probe it: change the `kid` to a single quote `'` and send the token.
   The server answers with a database error (`unrecognized token`). That
   proves the `kid` reaches a raw SQL query.
3. Try `1'OR'1'='1` as the `kid`. The error changes to "Invalid signature".
   That means the query ran and returned a key — but it returned the
   server's real key, and your signature does not match it. You cannot sign
   with the server's key.
4. So make the query return a key you chose, with UNION:

```
' UNION SELECT 'mysecret' --
```

   - `'` closes the server's opening quote.
   - `UNION SELECT 'mysecret'` adds your own row: the "key" is now the
     word `mysecret`, which you picked.
   - `--` comments out the rest of the server's query.
5. Now sign the token yourself: in jwt.io, set the header `kid` to that
   UNION string, change the payload `role` to `admin`, and type `mysecret`
   as the HS256 secret.
6. Paste the new token into the Endpoint Tester. The server runs the query,
   gets `mysecret` as the key, checks your stamp made with `mysecret` —
   match — and reads role `admin`.

## Why it works

Two flaws stacked: the `kid` was injected into SQL, and the query's result
became the verification key. Controlling the query meant controlling the key,
and controlling the key meant forging any token.

## The fix

Use parameterized queries — never build SQL from token values. Validate the
`kid` against a fixed list of known key IDs before looking anything up.
