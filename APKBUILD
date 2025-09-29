pkgname=tmpl
pkgver=1.11
pkgrel=0
pkgdesc="A lock-free deduplication cloud backup tool"
url="https://github.com/tmc/tmpl"
arch="aarch64"
license="https://github.com/tmc/tmpl/blob/master/LICENSE.md"
depends=""
makedepends=""
checkdepends=""
subpackages=""
source="https://github.com/tmc/tmpl/releases/download/v$pkgver/tmpl_linux_arm64"
builddir="$srcdir/$pkgname-$pkgver"

prepare() {
	default_prepare
}

build() {
	chmod 755 "$srcdir/tmpl_linux_arm64"
}

check() {
	"$srcdir/tmpl_linux_arm64"
}

package() {
	ls
	mkdir -p "$pkgdir/usr/bin"
	cp "$srcdir/tmpl_linux_arm64" "$pkgdir/usr/bin/tmpl"
}

sha512sums="
a9b9d1c29b066a13bb7c9579775782a46de1f67fc305f1e1a891d518bf258c8938b1f5b6d59a9912b8ebf9a5e97377675c39fb7aac1e26e30917574596643e5d  tmpl_linux_arm64
"
