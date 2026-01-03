pkgname=ngtcp2
pkgver=1.19.0
pkgrel=1
pkgdesc='Implementation of IETF QUIC protocol'
arch=('x86_64')
url='https://github.com/ngtcp2/ngtcp2'
license=('MIT')
depends=(
    'glibc'
    'openssl'
    'gnutls'
)
makedepends=(
    'brotli'
)
provides=(
    'libngtcp2.so'
    'libngtcp2_crypto_gnutls.so'
    'libngtcp2_crypto_ossl.so'
)
source=(https://github.com/ngtcp2/ngtcp2/releases/download/v${pkgver}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(f11f7da5065f2298f8b5f079a11f1a6f72389271b8dedd893c8eb26aba94bce9)

prepare() {
    cd ${pkgname}-${pkgver}

    autoreconf -i
}

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --with-libbrotlienc
        --with-libbrotlidec
        --with-gnutls
        --enable-lib-only
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
