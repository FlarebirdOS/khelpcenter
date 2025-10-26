pkgname=khelpcenter
pkgver=25.08.2
pkgrel=1
pkgdesc="Application to show KDE Applications documentation"
arch=('x86_64')
url="https://apps.kde.org/khelpcenter"
license=('LGPL-2.0-or-later')
groups=('kde-applications' 'kde-system')
depends=(
    'gcc-libs'
    'glibc'
    'karchive'
    'kbookmarks'
    'kcompletion'
    'kconfig'
    'kconfigwidgets'
    'kcoreaddons'
    'kdbusaddons'
    'kdoctools'
    'ki18n'
    'kio'
    'kservice'
    'ktexttemplate'
    'kwidgetsaddons'
    'kwindowsystem'
    'kxmlgui'
    'libxml2'
    'qt6-qtbase'
    'qt6-qtwebengine'
    'xapian-core'
)
makedepends=(
    'cmake'
    'extra-cmake-modules'
)
source=(https://download.kde.org/stable/release-service/${pkgver}/src/${pkgname}-${pkgver}.tar.xz)
sha256sums=(eb79e5454937b7baf444424ac02a97579ab80753908dbbeb551edd71f678b0da)

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D KDE_INSTALL_LIBDIR=lib64
        -D KDE_INSTALL_LIBEXECDIR=libexec
        -D BUILD_TESTING=OFF
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
