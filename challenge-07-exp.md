# Challenge 7 — Expiration (exp)

## The idea

Every token has an `exp` claim: the time after which it is dead. A safe
server checks `exp` on every request and rejects expired tokens. This server
never checks it, so an expired token works exactly like a live one — forever.

## Steps

1. Log in and copy the token. In jwt.io you can see `iat` (issued at) and
   `exp` (expiry). In this lab tokens live 15 minutes.
2. Prove the flaw: take an expired token (any token older than 15 minutes)
   and paste it into the lab's Endpoint Tester.
   - If the server enforced expiry, you would get a "token expired" error.
   - Instead you get "Access denied. Administrator role required." That
     means the server accepted the token and only refused because the role
     is `employee`. Expiry is not checked.
3. Now you need an expired token with the `admin` role. The lab leaks one:
   click the "View Leaked Audit Token" button. It shows an old admin token
   from the audit logs.
4. Paste that leaked token into the Endpoint Tester. It works even though it
   expired long ago.

## Why it works

Expiry only protects you if the server checks it. Here it never does, so a
stolen old token never dies.

## The fix

Always check `exp` (and `iat`) when verifying a token. Keep lifetimes short,
and make sure logout actually kills the token (a blocklist, or short
lifetimes plus refresh tokens).
