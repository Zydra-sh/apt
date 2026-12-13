# Zydra apt repository

The signed apt repository for `zydra`, the Zydra client. Multiplexer locally. Desktop at `ssh zydra.sh`.

GitHub Pages serves this repository's `main` branch at https://zydra-sh.github.io/apt. The release workflow of [Zydra-sh/zydra-client](https://github.com/Zydra-sh/zydra-client) adds each release's `.deb` files here and signs the repository again. Nobody edits it by hand. Issues and questions go to [zydra-client](https://github.com/Zydra-sh/zydra-client/issues).

## Install

Debian 12 or newer and Ubuntu 24.04 or newer, on amd64 or arm64:

```sh
sudo install -d -m 0755 /etc/apt/keyrings
sudo curl -fsSLo /etc/apt/keyrings/zydra-archive-keyring.pgp https://zydra-sh.github.io/apt/zydra-archive-keyring.pgp
sudo curl -fsSLo /etc/apt/sources.list.d/zydra.sources https://zydra-sh.github.io/apt/zydra.sources
sudo apt update
sudo apt install zydra
```

## What those two files are

`zydra-archive-keyring.pgp` is the repository's public signing key. It goes in `/etc/apt/keyrings/` and not in `/etc/apt/trusted.gpg.d/`, so apt trusts it for this one repository and for nothing else.

`zydra.sources` is the repository's entry for apt, in the deb822 format:

```
Types: deb
URIs: https://zydra-sh.github.io/apt
Suites: stable
Components: main
Signed-By: /etc/apt/keyrings/zydra-archive-keyring.pgp
```

`Signed-By` ties the entry to that key file. If the repository's `InRelease` is signed by any other key, or a package index changed after signing, `apt update` refuses it.

Before you trust the key, check its fingerprint:

```sh
gpg --show-keys /etc/apt/keyrings/zydra-archive-keyring.pgp
```

It has to print `7590E186769E04D1A74DD07C68070938615AD56D` (ed25519, `Zydra apt signing <hello@zydra.sh>`, expires 2031-12-12). `zydra.asc` here is the same key in text form.

## Updates and removal

`sudo apt update && sudo apt upgrade` picks up new releases. `zydra update` tells you the same thing when it sees a newer version.

To remove it:

```sh
sudo apt remove zydra
sudo rm /etc/apt/sources.list.d/zydra.sources /etc/apt/keyrings/zydra-archive-keyring.pgp
```

## Without the repository

Every [release](https://github.com/Zydra-sh/zydra-client/releases) also has the `.deb` files on their own (`sudo apt install ./zydra_*.deb`). A `.deb` installed that way gets no updates.
