# JWT — A Simple Introduction

Everything you need to understand the 9 challenges in this repo. Written in
plain words, no background needed.

## What is a JWT?

JWT stands for JSON Web Token. It is a way for a server to prove who you are
without remembering you.

Think of it like an **ID card with a stamp**:

- A **session cookie** is like a coat-check ticket. The ticket only has a
  random number on it. The server keeps your real details in a cupboard and
  looks them up by the number. If you change the number, the lookup finds
  nothing and you get logged out.
- A **JWT** is like a stamped ID card. Your details (name, role, expiry) are
  written on the card itself, and the server stamps it so nobody can change
  the writing. The server keeps nothing — it just checks the stamp and reads
  the card.

Trade-off: a session can be cancelled any time (the server just throws the
ticket away), but it needs storage and a lookup. A JWT needs no lookup and
scales well, but a stolen token works until it expires and is hard to cancel.

## The three parts

A JWT has three parts, separated by dots:

```
header.payload.signature
```

All three are **base64url-encoded**. That is just a way of writing data in
plain text — it is **not encryption**. Anyone can read a JWT's contents.
Only the signature proves nobody changed it.

### 1. Header

Says *how* the token is signed. Example:

```json
{
  "alg": "RS256",
  "typ": "JWT",
  "kid": "corp-rsa-1"
}
```

- `alg` — the signing algorithm (RS256, HS256, or `none`).
- `typ` — always `JWT`.
- `kid` — the key ID: a label naming which key the server should check the
  stamp with.

### 2. Payload

The claims — the writing on the card. Example:

```json
{
  "sub": "j.miller",
  "name": "Jordan Miller",
  "role": "employee",
  "iat": 1796525828,
  "exp": 1796526728
}
```

- `sub` — who the token belongs to.
- `role` — what the user is allowed to do (this is what the challenges
  change to `admin`).
- `iat` — issued at (Unix time: seconds since 1 Jan 1970).
- `exp` — expiry time. After this, the token is dead — if the server
  checks it.

### 3. Signature

The stamp. The server makes it from the first two parts plus a secret key.
If anyone changes even one letter in the header or payload, the stamp no
longer matches.

## How the stamp works

Two kinds of stamps:

### HS256 — one shared secret (HMAC)

HS256 is HMAC with SHA-256. The server has one secret string, and both
stamping and checking use that same secret. Think of it as a secret ink
stamp: the same ink makes the stamp and checks it.

- Anyone who knows the secret can stamp any token.
- The secret must be long and random. A weak secret can be guessed or
  cracked with a wordlist.

### RS256 — a key pair

RS256 uses two mathematically linked keys:

- The **private key** stamps the token. Only the server has it.
- The **public key** checks the stamp. Anyone can have it — it can never
  make a stamp, only check one.

You cannot work out the private key from the public key. That is the whole
point: the public half is safe to share.

HMAC is byte-exact: the stamp is computed from the exact bytes of
`header.payload` plus the exact bytes of the key. Change one byte and the
stamp changes completely.

## How login works, step by step

1. You send your username and password.
2. The server checks them.
3. The server builds a payload (your name, role, expiry).
4. The server stamps it with its key. This is the token.
5. The server sends the token back to your browser, stored as a cookie.
6. Your browser sends the token with every request.
7. The server reads the header to find the algorithm and the `kid`.
8. The server finds the right key.
9. The server checks the stamp. If it matches, the claims are trusted.
10. The server checks the role and decides what you may do.

Steps 7–9 are where every attack in this repo lives.

## The header fields that touch the key

This is the most important part. To check the stamp, the server needs a key.
The question is always: **who chooses that key — the server, or the token?**

- `kid` — **names** a key. Safe *only* if the server looks the name up in
  its own fixed list. Dangerous if the server builds a file path from it
  (Challenge 5) or pastes it into a database query (Challenge 9).
- `jwk` — **supplies** the key itself, inside the token. Dangerous if the
  server uses it (Challenge 4): you would be handing the guard your own
  stamp pad.
- `jku` — **directs** the server to a URL to download keys from. Dangerous
  if the server fetches from any URL (Challenge 6): you would be telling
  the guard where to fetch *your* pad from.

## The one rule

A token may **name** a key. It must never **supply** the key, and never
**direct** the server where to get one. And the server must **actually
verify** the signature before trusting any claim.

## The 9 attacks in this repo

| # | Challenge | Which step did the server skip? |
|---|-----------|----------------------------------|
| 1 | alg=none | Let the token choose "don't verify" |
| 2 | Key confusion | Used a public key as a secret |
| 3 | Weak secret | The secret was guessable |
| 4 | jwk | Trusted a key from inside the token |
| 5 | kid path traversal | Built a file path from the `kid` |
| 6 | jku | Fetched keys from a URL in the token |
| 7 | exp | Never checked if the token expired |
| 8 | Unverified claims | Read the token, never checked the stamp |
| 9 | kid SQL injection | Pasted the `kid` into a database query |

## How to read a token yourself

- Paste it into https://jwt.io — it shows the header and payload.
- Or decode the middle part: it is base64url, so any base64 decoder works.
- Remember: reading is not verifying. jwt.io's green "signature verified"
  only means the stamp matches the secret *you typed in*.

## The fix, in one paragraph

The server must choose the verification key from its own store, using a
`kid` it validates against a fixed list. It must only accept the algorithms
it trusts (never `none`), always check the signature before reading any
claim, and always check `exp`. Keys must never come from the token — not
embedded in it, not from a URL in it, and not from a database query built
from it.
