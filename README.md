# cgos-keyring

PGP signing key and `[cgos]` pacman repo config for **CanadianGamer OS (CGOS)**. Installing this package is the only manual step needed to start pulling CGOS packages — everything downstream (`cgos-defaults`, etc.) depends on it and installs cleanly from the repo afterward.

## Bootstrapping a fresh system

The repo isn't trusted yet, so grab the package directly and install it with `pacman -U`:

```sh
curl -LO https://cgos-repo.canadian-gamer.com/x86_64/cgos-keyring-1.0-1-any.pkg.tar.zst
sudo pacman -U cgos-keyring-1.0-1-any.pkg.tar.zst
```

Its `.install` script imports and locally signs the CGOS key, then appends the `[cgos]` block to `/etc/pacman.conf`:

```
[cgos]
SigLevel = Required
Server = https://cgos-repo.canadian-gamer.com/x86_64
Server = https://cgos-repo-cd5cb0.gitlab.io/x86_64
```

From there, `sudo pacman -Syu` picks up the repo and every other CGOS package (including future updates to this one) installs and verifies normally.

## Key rotation

If the CGOS signing key is ever rotated, bump `pkgver`/`pkgrel`, update the `sha256sums` in `PKGBUILD` to match the new `cgos-repo.pub`, and update the fingerprint in `cgos-keyring.install`. Existing installs pick up the new key on their next `cg update` / `pacman -Syu`.

## Building

```sh
makepkg -si                          # build and install locally
makepkg --printsrcinfo > .SRCINFO    # regenerate .SRCINFO before publishing
```
