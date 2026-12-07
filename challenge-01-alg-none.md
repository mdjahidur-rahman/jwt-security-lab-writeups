# Challenge 1 — Unsigned Token (alg=none)

## The idea

A JWT header says which algorithm was used to sign the token, in the `alg`
field. `alg: none` means "no signature". A safe server ignores that and only
accepts the algorithms it trusts. This server obeys whatever the header says,
so if you tell it `none`, it skips the signature check completely.

## Steps

1. Log in as `j.miller` and copy the `access_token` cookie (F12 → Application
   → Cookies).
2. Paste the token into https://jwt.io.
3. In the header, change `"alg": "RS256"` to `"alg": "none"`.
4. In the payload, change `"role": "employee"` to `"role": "admin"`.
5. Delete the signature part (the third part of the token, after the second
   dot).
6. Use the new token. The server trusts it because it never checked a
   signature.

## Why it works

The server trusted the header to choose how to verify, instead of enforcing
its own rule. The header is attacker-controlled, so the attacker just picks
"don't verify".

## The fix

Server-side, only accept a fixed list of algorithms (for example, only
RS256). Reject `none` outright, and never let the token decide how it gets
verified.
