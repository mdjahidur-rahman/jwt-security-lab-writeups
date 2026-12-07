# Challenge 3 — Weak Secret

## The idea

HS256 tokens are stamped with a shared secret. If that secret is short,
guessable, or a well-known example string, anyone can find it and then sign
any token they want.

## Steps

1. Log in and copy the token. The header says HS256.
2. Run the token through CookieMonster
   (https://github.com/iangcarroll/cookiemonster) with a wordlist. It cracks
   the secret.
3. The secret turns out to be `a-string-secret-at-least-256-bits-long`
   (the famous example secret from jwt.io).
4. Go to jwt.io, paste the token, change the payload `role` to `admin`, and
   type that secret into the "Verify Signature" box.
5. Copy the new token and use it.

## Why it works

The secret was weak, so finding it was just a wordlist lookup. Once you have
the secret, you can stamp any claims you like and the server trusts them.

## The fix

Use a long, random secret (at least 256 bits of real randomness), never an
example string, and rotate it. Better still, use RS256 so there is no shared
secret to guess.
