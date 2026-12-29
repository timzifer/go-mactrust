# go-mactrust

<p align="center">
  <img src="docs/images/gopher.png" alt="go-mactrust gopher" width="200">
</p>

[![CI](https://github.com/timzifer/go-mactrust/actions/workflows/ci.yml/badge.svg)](https://github.com/timzifer/go-mactrust/actions/workflows/ci.yml)
[![Go Reference](https://pkg.go.dev/badge/github.com/timzifer/go-mactrust.svg)](https://pkg.go.dev/github.com/timzifer/go-mactrust)
[![Release](https://img.shields.io/github/v/release/timzifer/go-mactrust?sort=semver)](https://github.com/timzifer/go-mactrust/releases)
[![Go version](https://img.shields.io/github/go-mod/go-version/timzifer/go-mactrust)](go.mod)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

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

## Related modules

Small modules for desktop programs in Go. Each can be used on its own, builds without cgo and is under MIT.

| Module | What |
|---|---|
| [systray](https://github.com/timzifer/systray) | A system tray icon with a menu, for macOS and Windows |
| [keryx](https://github.com/timzifer/keryx) | Desktop notifications |
| [argos](https://github.com/timzifer/argos) | Sleep, wake, display, lock and screen saver events on macOS, Windows and Linux |
| [go-macapp](https://github.com/timzifer/go-macapp) | Your program as macOS sees it: `NSApp`, main loop, menus, bundle, start at login |
| [go-objc](https://github.com/timzifer/go-objc) | The Objective-C runtime: checked binding tables, classes made in Go |

## Working on it

```sh
CGO_ENABLED=1 go test -race ./...                                    # needs a Mac
MACTRUST_TEST_TOUCHID=1 go test -run Manual -v ./secureenclave       # needs a finger
```

See [CONTRIBUTING.md](CONTRIBUTING.md). Report security issues privately, as described in
[SECURITY.md](SECURITY.md).

## License

[MIT](LICENSE)
