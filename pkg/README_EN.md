[简体中文](README.md) | **English** | [Русский](README_RU.md)

# pkg/

This directory contains reusable Go libraries that are imported by modules in [`apps/`](../apps/); it does not produce binaries directly.

| Directory | Purpose | Used by |
|------|------|--------|
| [music/](music/README_EN.md) | Local music library scanning, HTTP file server, LX Sync Server fallback | [`apps/chat`](../apps/chat/README_EN.md) |

## Adding a shared library

If you want to reuse Go code across multiple `apps/` modules, put it in `pkg/<name>/` and add the following to the consumer's `go.mod`:

```go
require github.com/cxjava/open-xiaoai/pkg/<name> v0.0.0

replace github.com/cxjava/open-xiaoai/pkg/<name> => ../../pkg/<name>
```

Do not put internal code that is used by only a single app here — prefer `apps/<name>/internal/` or a subdirectory inside the package.
