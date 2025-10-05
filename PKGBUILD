pkgname=zbar
pkgver=0.23.93
pkgrel=1
pkgdesc="Application and library for reading bar codes from various sources"
arch=('x86_64')
url="https://github.com/mchehab/zbar"
license=('LGPL-2.1-or-later')
depends=(
    'dbus'
    'imagemagick'
    'libice'
    'libjpeg-turbo'
    'libsm'
    'libx11'
    'libxv'
    'v4l-utils'
)
makedepends=(
    'docbook-xsl'
    'libxt'
    'libzip'
    'ocl-icd'
    'python'
    'xmlto'
)
source=(https://github.com/mchehab/zbar/archive/${pkgver}/${pkgname}-${pkgver}.tar.gz
    zbar-pkgconfig.patch::https://github.com/mchehab/zbar/commit/368571ffa1a0f6cc41f708dd0d27f9b6e9409df8.patch
    zbar-configure.patch::https://github.com/mchehab/zbar/commit/a549566ea11eb03622bd4458a1728ffe3f589163.patch)
sha256sums=(212dfab527894b8bcbcc7cd1d43d63f5604a07473d31a5f02889e372614ebe28
    ee6db25d4102d73eb3f6c7c4545d3581b08b5168cf9e5e1809318968f1988375
    d34f3156a4a4b21541eddac7ed3477721194f92a63ec8462ec796e7fa097bc7c)

prepare() {
    cd ${pkgname}-${pkgver}

    patch -Np1 -i ${srcdir}/zbar-pkgconfig.patch
    patch -Np1 -i ${srcdir}/zbar-configure.patch

    autoreconf -vfi
}

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --disable-static
        --without-java
        --with-python=python3
        --without-gtk
        --without-qt
        --with-dbusconfdir=/etc
        --docdir=/usr/share/doc/${pkgname}-${pkgver}
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
