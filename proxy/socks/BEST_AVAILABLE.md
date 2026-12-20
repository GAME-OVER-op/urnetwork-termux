# Best-available exit selection

Stock `proxy-socks` requires one of `--city`, `--country`, `--region` or
`--provider-id`. Without any of them it prints the list of locations and
exits with an error.

This branch adds a small change in `getProviderSpec`: when no location or
provider is specified, it returns a single `connect.ProviderSpec` with
`BestAvailable: true`. That is the same spec used by the Android app's
"connect best available" path, so the client lets URnetwork choose and
rotate between the currently best exits.

Usage:

```sh
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -trimpath -o proxy-socks ./socks
./proxy-socks --addr 127.0.0.1:9999 --jwt "$JWT"
```
