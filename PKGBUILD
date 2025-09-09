pkgname=at-spi2-core
pkgver=2.56.4
pkgrel=1
pkgdesc="Protocol definitions and daemon for D-Bus at-spi"
arch=('x86_64')
url="https://gitlab.gnome.org/GNOME/at-spi2-core"
license=('LGPL-2.1-or-later')
depends=(
    'bash'
    'dbus'
    'glib2'
    'glibc'
    'gsettings-desktop-schemas'
    'libx11'
    'libxi'
    'libxtst'
    'systemd'
    'xorg-xprop'
)
makedepends=(
    'glib2-devel'
    'gobject-introspection'
    'libxml2'
    'meson'
    'python-gi-docgen'
    'python-sphinx'
    'systemd'
)
source=(https://download.gnome.org/sources/at-spi2-core/${pkgver%.*}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(dbe35b951499e1d6f1fb552c2e0a09cea7cba2adf6c2eba0b2c85b6c094a3a02)

build() {
    cd ${pkgname}-${pkgver}

    local meson_args=(
        -D gtk2_atk_adaptor=false
        -D docs=true
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package() {
    cd ${pkgname}-${pkgver}

    ${meson_install} ${pkgdir}
}
