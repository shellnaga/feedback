<p align="center"><img src="logo.svg" width="96" height="96" alt="Shell'Naga logo"></p>

# Shell'Naga

A native terminal and SSH client, written in Rust. Tabs and split panes, WSL, PowerShell, Git Bash and cmd in one
window, a native SSH client with jump hosts, SFTP, mosh and tmux, drawn on the GPU. Free, no account.

It runs on:

- Windows 11, 64-bit
- Linux x86_64, with Wayland or X11
- macOS 13 Ventura or later, on Apple silicon and Intel (one universal app)

**The source code is not in this repository.** Shell'Naga is closed-source software distributed under its
[license agreement](https://shellnaga.sh/eula). This repository is where we publish release notes and installers
and where you report bugs and share ideas.

## Download

- **[shellnaga.sh/#download](https://shellnaga.sh/?utm_source=github&utm_medium=readme#download)** is the official download page.
- **[Releases](https://github.com/shellnaga/feedback/releases)** carry the same installers as the site, byte for byte,
  with one `SHA256SUMS` for all of them: for Windows 11 (64-bit) the installer (`.msi`) and the portable `.zip`; for
  Linux (x86_64, Wayland or X11) the AppImage, which runs on any distribution, the `.deb` (Debian, Ubuntu) and the
  `.rpm` (Fedora). Installing the `.deb` or the `.rpm` adds the signed Shell'Naga repository, so updates come with
  `apt upgrade` or `dnf upgrade`. The in-app update check uses shellnaga.sh. Releases before 0.3.0 have one checksum
  file per system (`SHA256SUMS.txt`, `SHA256SUMS-linux.txt`).
- **Scoop** (Windows): `scoop bucket add shellnaga https://github.com/shellnaga/scoop-shellnaga`, then
  `scoop install shellnaga/shellnaga`.
- For the Mac, the Releases also carry the universal disk image `shellnaga-<version>-universal.dmg`. The app is not notarized
  by Apple yet, so macOS asks you to confirm the first time you open it: System Settings › Privacy & Security › Open
  Anyway ([steps](https://shellnaga.sh/?utm_source=github&utm_medium=readme#gatekeeper)).

## Verify a download

Every release has one `SHA256SUMS` next to the installers. Download it to the folder of the installer, then:

- Windows: `(Get-FileHash .\shellnaga-<version>-x64-setup.msi).Hash`, and compare it with the line of the file in
  `SHA256SUMS`.
- Linux: `sha256sum -c --ignore-missing SHA256SUMS`.
- macOS: `grep universal.dmg SHA256SUMS | shasum -a 256 -c`.

## Linux package repository

The `.deb` and the `.rpm` from the [download page](https://shellnaga.sh/?utm_source=github&utm_medium=readme#download) set this up on their own: the
package carries the public key of the repository and adds the source when it installs, so `sudo apt upgrade` or
`sudo dnf upgrade` keeps Shell'Naga up to date. It adds nothing when you already set the repository up by hand, and
removing the package removes the source it added.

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

## Verify the apt key

The apt repository for Debian and Ubuntu (`https://repo.shellnaga.sh/apt`) is signed. The key is served by the same
host as the packages, so check its fingerprint against this page, which is published somewhere else, before you trust it.

The fingerprint of the primary key is:

```
4FBF 86E4 1563 1D0A 3EBD FE0D 362B E2A7 E491 2BD8
```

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

## What's new

See the [CHANGELOG](CHANGELOG.md) or the [Releases](https://github.com/shellnaga/feedback/releases) page.

## Report a bug

[Open a bug report](https://github.com/shellnaga/feedback/issues/new/choose). The form asks for the app version,
your operating system and its version, the shell you were using and the steps to reproduce. Please do not include passwords,
host names, keys or other personal data in logs and screenshots.

## Ideas and questions

Use [Discussions](https://github.com/shellnaga/feedback/discussions): feature ideas, how-to questions and
general feedback. Please search before posting; a bug belongs in [Issues](https://github.com/shellnaga/feedback/issues).

## More

- [Privacy policy](https://shellnaga.sh/privacy)
- [License agreement (EULA)](https://shellnaga.sh/eula)
- [Security policy](SECURITY.md)
- Contact: [support@shellnaga.sh](mailto:support@shellnaga.sh)
