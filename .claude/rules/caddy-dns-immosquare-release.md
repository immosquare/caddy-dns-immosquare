---
paths:
  - "provider.go"
  - "go.mod"
  - "CHANGELOG.md"
---

# caddy-dns-immosquare — release tags

- Tags are `vX.Y.Z`, with the `v`. This is a deliberate exception to the immosquare convention (`X.Y.Z`, no prefix): Go only recognizes a module version when its tag starts with `v` (https://go.dev/ref/mod#versions). Never rename these tags to match the other repositories: `xcaddy build` and `go get` would no longer find the releases.
- The `v` belongs to the tag only. The `Version` constant in `provider.go` and the `CHANGELOG.md` headings stay `X.Y.Z`.
- A pushed tag is final: `proxy.golang.org` keeps a copy of every version it has served, so moving or deleting the tag does not change what users download. Withdraw a bad version with a `retract` entry in `go.mod`, and publish the fix under the next number.
