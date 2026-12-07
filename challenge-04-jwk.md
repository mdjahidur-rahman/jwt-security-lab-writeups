# Challenge 4 — Embedded Key (jwk)

## The idea

A JWT header can carry a `jwk` field — the verification key itself, inside
the token. If the server uses the key from the token to check the stamp, the
attacker just puts their own key in the token and signs with their own
private key. The server checks the stamp with the attacker's key, so it
always matches.

## Steps

1. Log in and copy the token (RS256, `kid` is `corp-rsa-1`, no `jwk` yet).
2. Use jwt_tool (https://github.com/ticarpi/jwt_tool). It can embed a key
   and inject claims in one go:

```
python3 jwt_tool.py "FRESH_TOKEN" -X i -I -pc role -pv admin -b
```

- `-X i` — embed a key (the `jwk` header).
- `-I` — inject mode. Without this, the claim change is silently ignored.
- `-pc role -pv admin` — change the payload claim `role` to `admin`.
- `-b` — print only the token.

3. Copy the output token and use it.

## Setup traps (if jwt_tool breaks)

- Install with `pip install -r requirements.txt --break-system-packages`
  (Kali blocks plain pip installs).
- If it crashes with a config error, delete the half-written config file
  `~/.jwt_tool/jwtconf.ini` and run it again.
- Tokens expire 15 minutes after login — always use a fresh token.

## Why it works

The token supplied its own verification key. The server checked the stamp
against a key the attacker chose, so the check was meaningless.

## The fix

Never trust a key that arrives inside the token. Verify with keys from the
server's own store only, and ignore the `jwk` header.
