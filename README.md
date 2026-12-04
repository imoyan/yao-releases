# Yao

Yao runs GGUF language models locally. This repository distributes prebuilt command-line tools.

## Install

**Apple Silicon Mac and Ubuntu 24.04 (x86_64 or ARM64)**

```sh
(installer=$(curl --proto '=https' --proto-redir '=https' -fsSL https://github.com/imoyan/yao-releases/releases/download/v0.2.0-alpha.3/install.sh) && sh -c "$installer")
```

**Windows 11 x64**

```powershell
msiexec.exe /i https://github.com/imoyan/yao-releases/releases/download/v0.2.0-alpha.3/Yao-x64.msi /passive
```

Open a new terminal after installation finishes and run `yao --version`. Both commands install `yao` and `yao-gateway` for the current user. The macOS and Linux installer uses `~/.local/bin`. The Windows installer uses `%LOCALAPPDATA%\Yao\bin` and supports removal through Installed apps.

## Start a model

```sh
yao launch gemma4:e2b-iq3 --pull
```

The first launch downloads the model and its companion file (about 2.3 GiB). When the server is ready, open `http://127.0.0.1:8080`.

## Release verification

The [release files](https://github.com/imoyan/yao-releases/releases/tag/v0.2.0-alpha.3) include SHA-256 checksums and verification information for each platform. This prerelease uses ad hoc signing on Apple Silicon. The Windows MSI is unsigned. Follow your organization's software installation policy.

Yao is available under the [MIT license](LICENSE).
