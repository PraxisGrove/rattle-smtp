# rattle-smtp

Pure-Rattle Sans-I/O **RFC 5321 SMTP client state machine**, **RFC 5322 / MIME email builder**, and **RFC 8463 `ed25519-sha256` DKIM signer & verifier** for the [Rattle](https://github.com/anthropics/rattle) programming language (`x86_64-linux`).

## Features

- **Sans-I/O RFC 5321 State Machine (`SmtpClient`)** — Multiline reply reassembly (`250-...`), `EHLO`, RFC 3207 `STARTTLS` upgrade hook, SASL `AUTH PLAIN`, multiple `RCPT TO` recipients, `DATA` with RFC 5321 §4.5.2 dot-stuffing transparency, and `QUIT`.
- **Injection-Safe RFC 5322 / MIME Builder (`EmailMessage`)** — Rejects CR/LF/NUL header injection, encodes `text/plain`, `multipart/alternative` (`text/plain` + `text/html`), and Base64 binary attachments.
- **RFC 8463 `ed25519-sha256` DKIM (`dkim_sign_ed25519`, `dkim_verify_ed25519`)** — `relaxed/relaxed` header and body canonicalization with `SHA-256` + `Ed25519` domain signature generation and verification.

## Bazel Usage

```python
bazel_dep(name = "rattle_smtp", version = "0.1.0")
git_override(
    module_name = "rattle_smtp",
    remote = "https://github.com/PraxisGrove/rattle-smtp.git",
    commit = "<COMMIT_SHA>",
)
```

## License

Apache-2.0
