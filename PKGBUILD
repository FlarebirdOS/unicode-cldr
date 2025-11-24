shopt -s extglob

pkgname=(
    unicode-cldr
    unicode-cldr-annotations
)
pkgbase=unicode-cldr
pkgver=48
pkgrel=1
pkgdesc="Unicode Common Locale Data Repository"
arch=('x86_64')
url="http://cldr.unicode.org"
license=('Unicode-DFS-2016')
source=(https://unicode.org/Public/cldr/${pkgver}/cldr-common-${pkgver}.zip)
sha256sums=(06c7c698d6fd8d67cefac15a0206b0109b00e0ef1636f86f84449fa959561f74)

package_unicode-cldr-annotations() {
    pkgdesc="Unicode Common Locale Data Repository (annotations only)"

    cd common
    install -dm755 ${pkgdir}/usr/share/unicode/cldr/common
    cp -r annotations ${pkgdir}/usr/share/unicode/cldr/common/
}

package_unicode-cldr() {
    depends=('unicode-cldr-annotations')

    cd common

    install -dm755 ${pkgdir}/usr/share/unicode/cldr/common
    cp -r !(annotations) ${pkgdir}/usr/share/unicode/cldr/common/
}
