pkgname=fcitx5-lua
pkgver=5.0.15
pkgrel=1
pkgdesc="Lua support for Fcitx 5"
arch=('x86_64')
url="https://github.com/fcitx/fcitx5-lua"
license=('LGPL-2.1-or-later')
depends=(
    'fcitx5'
    'lua'
)
makedepends=(
    'cmake'
    'extra-cmake-modules'
    'git'
    'ninja'
)
source=(git+ssh://git@github.com/fcitx/fcitx5-lua.git#tag=${pkgver})
sha256sums=(868bf7cfbc412fdc00cc8f798a8ea19939071291270f2cc05301ef5633127f94)

build() {
    cd ${pkgname}

    local cmake_args=(
        -B flarebird-build
        -G Ninja
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
        -D BUILD_SHARED_LIBS=ON
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
