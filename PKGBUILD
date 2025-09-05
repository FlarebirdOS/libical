pkgname=libical
pkgver=3.0.20
pkgrel=1
pkgdesc="An open source reference implementation of the icalendar data type and serialization format"
arch=('x86_64')
url='https://github.com/libical/libical'
license=(
    'LGPL-2.1-only'
    'MPL-2.0'
)
depends=(
    'glibc'
    'glib2'
    'icu'
    'libxml2'
)
makedepends=(
    'cmake'
    'ninja'
    'vala'
    'gobject-introspection'
)
source=(https://github.com/libical/libical/releases/download/v${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(e73de92f5a6ce84c1b00306446b290a2b08cdf0a80988eca0a2c9d5c3510b4c2)

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -G Ninja
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
        -D SHARED_ONLY=yes
        -D ICAL_BUILD_DOCS=false
        -D GOBJECT_INTROSPECTION=true
        -D ICAL_GLIB_VAPI=true
        -D USE_BUILTIN_TZDATA=ye
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}

