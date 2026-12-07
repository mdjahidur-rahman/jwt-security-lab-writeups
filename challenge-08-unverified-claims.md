# Challenge 8 — Unverified Payload Claims

## The idea

Reading a JWT and verifying a JWT are two different jobs. Reading (decoding)
is just base64 — anyone can do it. Verifying means checking the signature
with the key. Some code only does the first job: it decodes the payload and
trusts whatever it says, and never checks the signature at all.

## Steps

1. Log in and copy the token.
2. Paste it into jwt.io and change the payload `role` from `employee` to
   `admin`.
3. Copy the new token and use it. The signature is now wrong — and it does
   not matter, because the server never checks it.

## Why it works

The server trusted claims it never verified. The signature is the only thing
that proves the claims came from the server, and it was never looked at.

## The fix

Never trust a claim before verifying the signature. Decode and verify are
two steps — always do both, and reject the token if verification fails.
