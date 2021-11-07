Welcome to the redir wiki!

## Why `redir` is GDPR compliant?

TODO

## Who is using `redir`?

- [changkun.de](https://changkun.de/s/)
- [golang.design](https://golang.design/s/)
- [qcrao.com](https://qcrao.com/s/)
- [gonewspaper.org](https://gonewspaper.org/s/)

## Troubleshooting

### Private Vanity URL Imports

1. Use `git` instead of `https` protocol
2. Configure `GOPRIVATE` environment variable of the import location, e.g. `changkun.de/x`

```
$ git config --global url."git@github.com:".insteadOf "https://github.com/"
$ echo "export GOPRIVATE=changkun.de/x" >> ~/.zshrc
```