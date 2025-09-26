pkgname=libvpl
pkgver=2.15.0
pkgrel=1
pkgdesc="Intel Video Processing Library"
arch=('x86_64')
url="https://intel.github.io/libvpl"
license=('MIT')
depends=(
    'gcc-libs'
    'glibc'
)
makedepends=('cmake')
options=('!emptydirs')
source=(https://github.com/intel/libvpl/archive/v${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(7218c3b8206b123204c3827ce0cf7c008d5c693c1f58ab461958d05fe6f847b3)

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -G 'Unix Makefiles'
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
        -D CMAKE_INSTALL_SYSCONFDIR=/etc
        -D BUILD_EXAMPLES=OFF
        -D BUILD_TESTS=ON
        -D INSTALL_EXAMPLES=OFF
        -W no-dev
    )

    export CFLAGS="${CFLAGS/-Wp,-D_FORTIFY_SOURCE=?/}"
    export CXXFLAGS="${CXXFLAGS/-Wp,-D_FORTIFY_SOURCE=?/}"

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build

    rm ${pkgdir}/{etc/vpl/vars.sh,usr/include/vpl/preview/{,legacy/}README.txt}
    rm -rf ${pkgdir}/usr/share/vpl/licensing
}

