<p align="center"><img src="logo.svg" width="96" height="96" alt="Shell'Naga logo"></p>

<h1 align="center">Shell'Naga</h1>

<p align="center">A native terminal and SSH client, written in Rust. Free, no account.</p>

<p align="center">
  <a href="https://shellnaga.sh/?utm_source=github&amp;utm_medium=readme#download"><b>Download</b></a> ·
  <a href="CHANGELOG.md">Changelog</a> ·
  <a href="https://github.com/shellnaga/feedback/issues/new/choose">Report a bug</a> ·
  <a href="https://github.com/shellnaga/feedback/discussions/categories/ideas">Share an idea</a>
</p>

<p align="center"><img src="screenshot.png" width="860" alt="Shell'Naga on Windows with three tabs open: a git status and a passing test run in the first one"></p>

> **The source code is not in this repository.** Shell'Naga is closed-source software under its
> [license agreement](https://shellnaga.sh/eula), free at home and at work. Here you find the releases, the changelog
> and the place to report bugs and share ideas.

## What it does

- **Local shells** in tabs and split panes: PowerShell, cmd, WSL and Git Bash on Windows, and your own shell on the other systems.
- **SSH** with saved profiles, an encrypted password vault, jump hosts, port forwarding and SSH agents.
- **SFTP** in a side panel, on the connection you already have open.
- **mosh** and **tmux -CC**, with tmux windows as tabs.
- **Serial, telnet and raw TCP** for routers, switches and boards.
- **Coding agents**: a sidebar shows which one is working, waiting for you or done.

The interface is in English, Spanish and Portuguese. See how it [compares with other terminals](https://shellnaga.sh/compare?utm_source=github&utm_medium=readme).

## Install

The [download page](https://shellnaga.sh/?utm_source=github&utm_medium=readme#download) picks the right file for you. The [releases](https://github.com/shellnaga/feedback/releases/latest)
have the same files, byte for byte.

| System | Requirements | Files | Package manager |
|---|---|---|---|
| Windows | Windows 11, 64-bit | `.msi` installer, portable `.zip` | Scoop |
| macOS | macOS 13 Ventura or later, Apple silicon or Intel | universal `.dmg`, signed and notarized by Apple | Homebrew |
| Linux | x86_64, Wayland or X11 | `.deb` (Debian, Ubuntu), `.rpm` (Fedora), AppImage (other distributions) | apt or dnf |

Scoop, on Windows:

```powershell
scoop bucket add shellnaga https://github.com/shellnaga/scoop-shellnaga
scoop install shellnaga/shellnaga
```

Homebrew, on macOS:

```sh
brew install --cask shellnaga/tap/shellnaga
```

On Linux, install the `.deb` or the `.rpm` once and updates come with `apt upgrade` or `dnf upgrade`
([details](#linux-package-repository)).

The Windows files are not code-signed yet, so SmartScreen may ask on the first run (More info, then Run anyway).
You can check the file first:

### Verify a download

Each release has a `SHA256SUMS` file. Download it to the same folder as the installer, then:

- Windows: run `(Get-FileHash .\shellnaga-<version>-x64-setup.msi).Hash` and compare it with the line of the file in
  `SHA256SUMS`.
- macOS: `grep universal.dmg SHA256SUMS | shasum -a 256 -c`
- Linux: `sha256sum -c --ignore-missing SHA256SUMS`

Releases before 0.3.0 have one checksum file per system (`SHA256SUMS.txt`, `SHA256SUMS-linux.txt`).

## Bugs, ideas and questions

- **Something is broken:** [open a bug report](https://github.com/shellnaga/feedback/issues/new/choose).
- **An idea:** post it in [Ideas](https://github.com/shellnaga/feedback/discussions/categories/ideas), or vote for one that is there.
- **A question:** ask in [Q&A](https://github.com/shellnaga/feedback/discussions/categories/q-a).
- **A security problem:** do not post it here. Follow the [security policy](SECURITY.md).

Issues and discussions are public: leave out passwords, private keys, host names and other personal data.

## Linux package repository

The `.deb` and the `.rpm` from the [download page](https://shellnaga.sh/?utm_source=github&utm_medium=readme#download) set this up on their own: the
package carries the public key of the repository and adds the source when it installs, so `sudo apt upgrade` or
`sudo dnf upgrade` keeps Shell'Naga up to date. It adds nothing when you already set the repository up by hand, and
removing the package removes the source it added.

<details>
<summary>Set it up by hand</summary>

To set it up by hand instead, for example to start with `apt install`, use the commands below. Both check the key
against the fingerprint in [Verify the apt key](#verify-the-apt-key) and stop if it differs. The key and the source they
write are yours: the package sees them, adds nothing, and leaves them in place when it is removed.

Debian and Ubuntu (64-bit, x86_64):

```sh
sudo apt-get install -y gnupg curl
sudo install -d -m 0755 /etc/apt/keyrings
KEY=$(mktemp) && curl -fsSL https://repo.shellnaga.sh/shellnaga.asc -o "$KEY"
gpg --show-keys --with-fingerprint "$KEY"
# The fingerprint above must be 4FBF 86E4 1563 1D0A 3EBD FE0D 362B E2A7 E491 2BD8. If it differs, stop.
gpg --show-keys --with-colons "$KEY" | grep -q '^fpr:::::::::4FBF86E415631D0A3EBDFE0D362BE2A7E4912BD8:$' && sudo tee /etc/apt/keyrings/shellnaga.asc < "$KEY" > /dev/null
rm -f "$KEY"
sudo tee /etc/apt/sources.list.d/shellnaga.sources > /dev/null <<'EOF'
Types: deb
URIs: https://repo.shellnaga.sh/apt
Suites: stable
Components: main
Architectures: amd64
Signed-By: /etc/apt/keyrings/shellnaga.asc
EOF
sudo tee /etc/apt/preferences.d/shellnaga > /dev/null <<'EOF'
Explanation: repo.shellnaga.sh provides only shellnaga: nothing else is ever installed from it
Package: *
Pin: origin repo.shellnaga.sh
Pin-Priority: -1

Explanation: the shellnaga package itself, at the default priority
Package: shellnaga
Pin: origin repo.shellnaga.sh
Pin-Priority: 500
EOF
sudo apt update && sudo apt install shellnaga
```

Fedora (64-bit, x86_64):

```sh
KEY=$(mktemp) && curl -fsSL https://repo.shellnaga.sh/shellnaga.asc -o "$KEY" && \
if gpg --show-keys --with-colons "$KEY" | grep -q '^fpr:::::::::4FBF86E415631D0A3EBDFE0D362BE2A7E4912BD8:$'; then
  sudo install -D -m 0644 "$KEY" /etc/pki/rpm-gpg/RPM-GPG-KEY-shellnaga && \
  sudo curl -fsSL https://repo.shellnaga.sh/rpm/shellnaga.repo -o /etc/yum.repos.d/shellnaga.repo && \
  sudo dnf install shellnaga
else
  echo 'Wrong signing key' >&2
fi
rm -f "$KEY"
```

</details>

## Verify the apt key

The apt repository for Debian and Ubuntu (`https://repo.shellnaga.sh/apt`) is signed. The key is served by the same
host as the packages, so check its fingerprint against this page, which is published somewhere else, before you trust it.

The fingerprint of the primary key is:

```
4FBF 86E4 1563 1D0A 3EBD FE0D 362B E2A7 E491 2BD8
```

<details>
<summary>How to check it, and the signing subkeys</summary>

1. Download the key and print its fingerprint:
   ```
   curl -fsSL https://repo.shellnaga.sh/shellnaga.asc -o shellnaga.asc
   gpg --show-keys --with-fingerprint shellnaga.asc
   ```
2. Compare it with the fingerprint above (`gpg` prints it with an extra space in the middle; the characters are the same).
3. Stop if it differs. Do not install the key, and write to [support@shellnaga.sh](mailto:support@shellnaga.sh).

The key is Ed25519, the user ID is `Shell'Naga apt <apt@shellnaga.sh>`, and it has two signing subkeys that expire on
2028-11-21: `7BE7 6D70 7DDF CA66 7B12 7AB4 2FB2 A633 6987 63C9` signs the repository, and
`E073 8F9E 7E76 A0A8 1A12 1CE8 7CD5 ACE6 F1C1 0E08` is the manual fallback. Both are trusted by the same key, so either
one can sign without any change on your machine. The primary key stays offline and never signs the repository.
The manual setup is in [Linux package repository](#linux-package-repository). We change this fingerprint only with a
notice on the site and in this repository.

</details>

## Links

[Website](https://shellnaga.sh/?utm_source=github&utm_medium=readme) · [Privacy policy](https://shellnaga.sh/privacy) ·
[License agreement](https://shellnaga.sh/eula) · [support@shellnaga.sh](mailto:support@shellnaga.sh)
