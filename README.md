# Bugspot Homebrew tap

Install the [Bugspot](https://bugspot.com) command-line client on macOS and Linux:

```bash
brew install bugspot/tap/bugspot-cli
```

The package is called `bugspot-cli`, but the command you run is `bugspot`.

Log in:

```bash
bugspot login --profile prod
```

Update:

```bash
brew upgrade bugspot-cli
```

The [install guide](https://bugspot.com/docs/guides/install-cli) has more options.

## About this repository

Each stable release updates the package file here automatically. Please don't edit it by hand, because the next release overwrites it.
