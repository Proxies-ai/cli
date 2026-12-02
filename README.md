# Proxies.ai CLI

Install `cifp` to manage Hyperproxies, vaults, and secure shares from your terminal.

## Install

```sh
brew install proxies-ai/tap/cifp
```

The npmjs.org package `@proxiesai/cli@0.1.0` is staged but not yet available.
Use Homebrew, GitHub Packages, or the native release downloads in the meantime.

The npm packages require Node.js 22 or later. Downloads are also available for
macOS and Linux (Arm64 and x64) and Windows (x64) from
[GitHub Releases](https://github.com/Proxies-ai/cli/releases).

GitHub Packages publishes the CLI as `@proxies-ai/cli`. It
[requires GitHub Packages authentication](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-npm-registry).

```sh
npm install -g @proxies-ai/cli --registry=https://npm.pkg.github.com/
```

## Sign in

```sh
cifp login
cifp whoami
cifp proxy list
cifp logout
```

For a remote terminal, use `cifp login --no-browser` and open the printed
address in your browser. Only approve codes from a login you initiated.
The CLI defaults to `https://proxies.ai`. Use a separate `--profile` for
each deployment if you override `--api-url`.

This repository contains distribution files, not the CLI implementation.
Native release archives contain the MIT license and third-party notices.
