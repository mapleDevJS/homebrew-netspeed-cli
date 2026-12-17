# Homebrew tap for Netspeed CLI

Install [Netspeed CLI](https://github.com/mapleDevJS/netspeed-cli), a terminal tool for measuring internet speed and latency, via Homebrew on macOS or Linux.

## Install and verify

```sh
brew install mapleDevJS/tap/netspeed-cli
netspeed-cli --version
```

Homebrew adds the tap automatically. This formula currently builds from source and installs Rust as a build dependency when needed. The first install can take longer than downloading a binary. If you prefer not to build from source, use the official [release binaries and checksums](https://github.com/mapleDevJS/netspeed-cli/releases/latest).

To run your first test, use `netspeed-cli`. The default mode contacts Speedtest.net and a selected test server. See the [CLI quick start](https://github.com/mapleDevJS/netspeed-cli#quick-start) for usage, privacy, and third-party service terms.

## Update or uninstall

```sh
brew update
brew upgrade mapleDevJS/tap/netspeed-cli
# To remove the package:
brew uninstall netspeed-cli
```

If Homebrew still shows the old `mapleDevJS/netspeed-cli` tap, see the [migration instructions](https://github.com/mapleDevJS/netspeed-cli#homebrew-macoslinux---recommended) in the upstream README.

## Get help

- **Homebrew install, upgrade, or formula issue:** [open an issue in this tap](https://github.com/mapleDevJS/homebrew-tap/issues/new/choose).
- **CLI behavior, measurements, or feature requests:** [go to Netspeed CLI issues](https://github.com/mapleDevJS/netspeed-cli/issues).
- **Security reports:** follow the [security policy](SECURITY.md); do not use public issues.

The [upstream release workflow](https://github.com/mapleDevJS/netspeed-cli/blob/main/HOMEBREW_PUBLISHING.md) owns formula generation. See [Contributing](CONTRIBUTING.md) for tap changes. This tap is [MIT licensed](LICENSE).
