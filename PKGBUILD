pkgname=qca
pkgver=2.3.10
pkgrel=1
pkgdesc="Qt Cryptographic Architecture"
arch=('x86_64')
url="https://userbase.kde.org/QCA"
license=('LGPL-2.1-or-later')
depends=(
    'ca-certificates'
    'gcc-libs'
    'glibc'
    'nss'
    'qt6-qtbase'
    'qt6-qt5compat'
)
makedepends=(
    'botan'
    'cmake'
    'doxygen'
    'libgcrypt'
    'libsasl'
    'openssl'
    'pkcs11-helper'
)
source=(https://download.kde.org/stable/qca/${pkgver}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(1c5b722da93d559365719226bb121c726ec3c0dc4c67dea34f1e50e4e0d14a02)

prepare() {
    cd ${pkgname}-${pkgver}

    sed -i 's@cert.pem@certs/ca-bundle.crt@' CMakeLists.txt
}

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
        -D QT6=ON
        -D BUILD_TESTS=OFF
        -D QCA_INSTALL_IN_QT_PREFIX=ON
        -D QCA_MAN_INSTALL_DIR:PATH=/usr/share/man
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
