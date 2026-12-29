# go-mactrust

**Secrets and identities on macOS for Go, without cgo.** Who is asking, may they, and where is the
secret kept?

| Package | What |
|---|---|
| [`secureenclave`](secureenclave) | keep a small secret behind Touch ID or the Apple Watch with a key in the Secure Enclave (`Available`, `Seal`, `Open`, `OpenAll` for several secrets with one approval) |
| [`keychain`](keychain) | small secrets as generic passwords in the login keychain (`Set`, `Get`, `Delete`), readable without a dialog by the program that stored them, e.g. for background work |
| [`peer`](peer) | the process behind a Unix socket by its audit token (`TokenOf`): PID, PID version, user and group IDs, audit session; `Running` tells whether it is still the same execution |
| [`codesign`](codesign) | the code signature of a running process by audit token (`Of`, `Satisfies`): system binary, App Store, Developer ID, ad hoc or unsigned, identifier, team ID, a short description for a UI |

- **No entitlement, no Apple developer account, no bundle.**
- **No application needed.** Nothing here touches `NSApp` or a run loop, so it works in a daemon as
  well.
- `CGO_ENABLED=0`, through [purego](https://github.com/ebitengine/purego) and
  [go-objc](https://github.com/timzifer/go-objc). macOS only; elsewhere the packages are empty.

> **Status: pre-release.** The API may change until v1.

```go
keyBlob, sealed, err := secureenclave.Seal(vaultKey) // asks nobody
...
vaultKey, err := secureenclave.Open(ctx, keyBlob, sealed, "unlock the vault") // Touch ID
```

```go
tok, err := peer.TokenOf(conn)  // who is at the other end of this socket?
sig, err := codesign.Of(tok)    // and what is it?
```

Why it works the way it does, with measurements: [docs/design.md](docs/design.md).

## Coming from appkit

The packages were a part of `github.com/timzifer/appkit` until v0.12. Only the import paths change:
`appkit/keychain` is `go-mactrust/keychain`, and so on. The text of errors begins with `mactrust/`
instead of `appkit/`. What was sealed or stored before stays readable. Numbers such as `appkit#12`
in the history belong to that repository.

## Working on it

```sh
CGO_ENABLED=1 go test -race ./...                                    # needs a Mac
MACTRUST_TEST_TOUCHID=1 go test -run Manual -v ./secureenclave       # needs a finger
```

Report security issues privately through
[GitHub](https://github.com/timzifer/go-mactrust/security/advisories/new), not in an issue.

## License

[MIT](LICENSE)
