# JWT Security Lab — Write-ups

Simple write-ups for the 9 JWT challenges in the CorpPortal lab.

New to JWT? Start here: [JWT Introduction](jwt-introduction.md) — it explains what a JWT is, the three parts, and how the signature works.

## Lab platform

These write-ups are for the CorpPortal JWT Security Laboratory by XploitAsh:
https://github.com/XploitAsh/JWT-lab-latest

All credit for the lab itself goes to the author of that repo. This repo
only contains my write-ups of the challenges.

## How to run the lab

```
git clone https://github.com/XploitAsh/JWT-lab-latest
cd JWT-lab-latest
docker compose up --build
```

Open http://localhost:3000 and log in:

- Username: `j.miller`
- Password: `CorpPortal2026!`

You start as `employee`. Each challenge asks you to become `admin`.
Tokens expire 15 minutes after login, so use a fresh token for every try.

## The one rule behind all 9 challenges

The token must never choose its own verification key, and the server must
actually verify the signature. Every challenge below is the server skipping
one part of that rule.

## The challenges

| # | Name | The flaw in one line |
|---|------|----------------------|
| 1 | Unsigned Token (alg=none) | Server obeys the `alg` header, so `none` skips verification |
| 2 | Key Confusion (RS256 to HS256) | Server uses the RSA public key as an HMAC secret |
| 3 | Weak Secret | The HS256 secret is guessable |
| 4 | Embedded Key (jwk) | The token carries its own verification key |
| 5 | Key ID Path Traversal (kid) | The `kid` is used to build a file path |
| 6 | Remote Key Set (jku) | The server fetches keys from a URL in the token |
| 7 | Expiration (exp) | The server never checks if the token expired |
| 8 | Unverified Claims | The server reads the token but never checks the signature |
| 9 | Key ID SQL Injection (kid) | The `kid` is pasted straight into a database query |

## Files

- `jwt-introduction.md` — start here: what a JWT is, the three parts, how
  the stamp works, and the one rule behind all 9 attacks
- `challenge-01-alg-none.md`
- `challenge-02-key-confusion.md`
- `challenge-03-weak-secret.md`
- `challenge-04-jwk.md`
- `challenge-05-kid-path-traversal.md` — blank template, fill it in yourself
- `challenge-06-jku.md`
- `challenge-07-exp.md`
- `challenge-08-unverified-claims.md`
- `challenge-09-kid-sqli.md`

## How to use these

Read "The idea" first so you understand the flaw. Then follow the steps.
Each file ends with "The fix" — what a developer should do so the attack
stops working.
