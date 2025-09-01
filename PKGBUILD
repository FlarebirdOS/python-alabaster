pkgname=python-alabaster
pkgver=1.0.0
pkgrel=1
pkgdesc="Lightweight, configurable Sphinx theme"
arch=('x86_64')
url="https://pypi.org/project/alabaster/"
license=('BSD-3-Clause')
depends=('python')
makedepends=(
    'python-build'
    'python-flit-core'
    'python-installer'
    'python-wheel'
)
source=(https://github.com/sphinx-doc/alabaster/archive/${pkgver}/${pkgname#*-}-${pkgver}.tar.gz)
sha256sums=(10f054e53bb5417658bdf242ed51e0189816423b0908dfffbc7eaa4382459bce)

build() {
	cd ${pkgname#*-}-${pkgver}

	python3 -m build --wheel --no-isolation --skip-dependency-check
}

package() {
	cd ${pkgname#*-}-${pkgver}

	python3 -m installer --destdir=${pkgdir} dist/*.whl
}
