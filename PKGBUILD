# Maintainer: canadiangamer
pkgname=cgos-keyring
pkgver=1.0
pkgrel=1
pkgdesc="PGP key and pacman repo config for CanadianGamer OS (CGOS)"
arch=('any')
url="https://gitlab.com/canadiangamerOS/cgos-keyring"
license=('MIT')
install=cgos-keyring.install

source=('cgos-repo.pub::https://cgos-repo.canadian-gamer.com/x86_64/cgos-repo.pub')
sha256sums=('0667efecca78d5f321f4f52866079950b196d20bc925a2e9fce5b03c7faeb0d5')

package() {
    install -Dm644 "$srcdir/cgos-repo.pub" "$pkgdir/usr/share/cgos-keyring/cgos-repo.pub"
}
