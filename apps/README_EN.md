[简体中文](README.md) | **English** | [Русский](README_RU.md)

# apps/

This directory contains binary projects that can be deployed and run independently. Each subdirectory has its own `go.mod`, `build.sh`, and `README.md`.

| Directory | Role | Deployment location |
|------|------|----------|
| [client/](client/README_EN.md) | Client running on the XiaoAI speaker: connects to the Server, forwards audio, reports events | XiaoAI speaker (ARMv7) |
| [chat/](chat/README_EN.md)     | Chat AI Server connected to an OpenAI-compatible API (text streaming + TTS, with a `/admin` web admin page) | Server / local machine |
| [gemini/](gemini/README_EN.md) | Real-time voice Server connected to the Gemini Live API (half-duplex direct PCM connection) | Server / local machine |

## Build

Each subdirectory has a `build.sh` that outputs the artifacts to the `dist/` directory inside it. To build all artifacts in one go, use the `justfile` in the repository root:

```shell
# 仓库根目录
just build           # 构建 client + chat + gemini
just build-client    # 仅构建 client（默认 ARMv7）
just build-chat      # 仅构建 chat（默认 Linux x86_64）
just build-gemini    # 仅构建 gemini（默认 Linux x86_64）
```

Release artifacts (with UPX compression and tar.gz archives) are packaged uniformly by the `.goreleaser.yaml` in the repository root.

## Module dependencies

- `apps/chat` depends on [`apps/client`](client/) and [`pkg/music`](../pkg/music/)
- `apps/gemini` depends on [`apps/client`](client/)
- `apps/client` does not depend on other internal modules

Dependencies point to local paths via the `replace` directive in each module's `go.mod`, so no extra workspace configuration is needed.
