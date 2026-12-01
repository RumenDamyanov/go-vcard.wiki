# 🧪 Development

```bash
make quality
go test ./...
go test -race -coverprofile=coverage.out ./...
```

`make quality` runs `go vet` and `go test` in the core module. CI also tests the adapter modules and builds the examples.

See [CONTRIBUTING.md](https://github.com/RumenDamyanov/go-vcard/blob/master/CONTRIBUTING.md).
