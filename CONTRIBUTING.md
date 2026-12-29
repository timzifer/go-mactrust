# Contributing

Issues and pull requests are welcome. For a larger change, open an issue
first so we can agree on the API before you write the code.

## Before you open a pull request

CI runs the same checks. The tests need a Mac:

```sh
gofmt -l .                     # prints nothing
go mod tidy -diff              # prints nothing
go generate ./... && git diff --exit-code
go vet ./...
CGO_ENABLED=1 go test -race -count=1 ./...
GOOS=darwin golangci-lint run  # v2
```

The module must keep building with `CGO_ENABLED=0`, for other systems than
macOS as well (where the library packages are empty).

## Conventions

- Everything goes through purego, no cgo.
- Nothing touches `NSApp` or a run loop: the packages also work in a daemon.
- New Objective-C messages go into the package's `symbols.txt`; run
  `go generate ./...` and commit the generated file.
- Tests that need a person are called `Manual` and run only when asked for, see
  [README.md](README.md#working-on-it). Say in the pull request which you ran.
- Design decisions are recorded in [docs/design.md](docs/design.md).
