# Maintainer: Shadichy <shadichy@blisslabs.org>

pkgname=cros-chaps
pkgver=0.0.1
pkgrel=1
pkgdesc='ChromiumOS PKCS#11 client library (libchaps)'
arch=('x86_64')
url='https://chromium.googlesource.com/chromiumos/platform2/+/HEAD/chaps'
license=('BSD-3-Clause')
depends=('cros-libbrillo' 'cros-libchrome' 'cros-metrics' 'cros-system-api' 'gcc-libs' 'glibc' 'nss' 'openssl' 'protobuf')
makedepends=('clang' 'compiler-rt' 'cros-common-mk' 'cros-dbus-bindings' 'git' 'gn' 'lld' 'llvm' 'ninja' 'pkgconf' 'python')
options=('!lto')

_local_src_dir=""

_resolve_local_src() {
  _local_src_dir=""
  local base=""
  [[ -n "${CROS_LOCAL_SRC:-}" ]] || return 0
  base="$(cd "${startdir:-$PWD}" && cd "${CROS_LOCAL_SRC}" 2>/dev/null && pwd)" || return 0
  [[ -d "${base}/tree/src/platform2/chaps" ]] && _local_src_dir="${base}/tree/src/platform2"
  [[ -z "${_local_src_dir}" && -d "${base}/src/platform2/chaps" ]] && _local_src_dir="${base}/src/platform2"
  [[ -z "${_local_src_dir}" && -d "${base}/platform2/chaps" ]] && _local_src_dir="${base}/platform2"
  return 0
}

_resolve_local_src
if [[ -n "${_local_src_dir}" ]]; then
  source=(
    '0001-fix-build-flags.patch'
    '0002-fix-missing-cstdint.patch'
  )
  sha256sums=(
    '78862de9521bb5b084cf9150090d7295c0fa58a1758543cdc9b7a1af006e6e44'
    '68966f0877f5853087557c0b4b41ac26720dc7202cab5aba96be83ef00b8cbe4'
  )
else
  source=(
    'platform2::git+https://chromium.googlesource.com/chromiumos/platform2.git#branch=main'
    '0001-fix-build-flags.patch'
    '0002-fix-missing-cstdint.patch'
  )
  sha256sums=(
    'SKIP'
    '78862de9521bb5b084cf9150090d7295c0fa58a1758543cdc9b7a1af006e6e44'
    '68966f0877f5853087557c0b4b41ac26720dc7202cab5aba96be83ef00b8cbe4'
  )
fi

prepare() {
  local src_dir="${srcdir}/platform2"

  _resolve_local_src
  [[ -z "${_local_src_dir}" ]] || src_dir="${_local_src_dir}"

  rm -rf "${srcdir}/work"
  mkdir -p "${srcdir}/work"

  install -Dm644 "${src_dir}/LICENSE" "${srcdir}/work/LICENSE"
  tar -C "${src_dir}/chaps" \
    --exclude='./.git' \
    --exclude='__pycache__' \
    --exclude='*.pyc' \
    --exclude='*.pyo' \
    -cf - . | tar -C "${srcdir}/work" -xf -

  patch -Np1 -d "${srcdir}/work" -i "${srcdir}/0001-fix-build-flags.patch"
  patch -Np1 -d "${srcdir}/work" -i "${srcdir}/0002-fix-missing-cstdint.patch"
}

build() {
  cd "${srcdir}/work"
  export CC=clang
  export CXX=clang++
  export AR=llvm-ar
  export PKG_CONFIG_IGNORE_CONFLICTS=1

  rm -rf "${srcdir}/out"
  platform2-arch-build \
    --pkg chaps \
    --src "${srcdir}/work" \
    --out "${srcdir}/out" \
    --libdir /usr/lib \
    --use-flags "" \
    --action configure

  mkdir -p "${srcdir}/out/.p2-workspace/chaps-client/chaps"
  go-generate-chromeos-dbus-bindings \
    -service-config="${srcdir}/work/dbus_bindings/dbus-service-config.json" \
    -proxy="${srcdir}/out/.p2-workspace/chaps-client/chaps/dbus-proxies.h" \
    -mock="${srcdir}/out/.p2-workspace/chaps-client/chaps/dbus-proxy-mocks.h" \
    "${srcdir}/work/dbus_bindings/org.chromium.Chaps.xml"

  ninja -C "${srcdir}/out/out/Default" chaps:libchaps
}

package() {
  # Deterministic, explicit installation only: NO `if` blocks, NO `|| true`.
  install -Dm755 "${srcdir}/out/out/Default/lib/libchaps.so" \
    "${pkgdir}/usr/lib/libchaps.so"
  install -Dm644 "${srcdir}/work/attributes.h" \
    "${pkgdir}/usr/include/chaps/attributes.h"
  install -Dm644 "${srcdir}/work/chaps.h" \
    "${pkgdir}/usr/include/chaps/chaps.h"
  install -Dm644 "${srcdir}/work/chaps_interface.h" \
    "${pkgdir}/usr/include/chaps/chaps_interface.h"
  install -Dm644 "${srcdir}/work/chaps_proxy_mock.h" \
    "${pkgdir}/usr/include/chaps/chaps_proxy_mock.h"
  install -Dm644 "${srcdir}/work/isolate.h" \
    "${pkgdir}/usr/include/chaps/isolate.h"
  install -Dm644 "${srcdir}/work/threading_mode.h" \
    "${pkgdir}/usr/include/chaps/threading_mode.h"
  install -Dm644 "${srcdir}/work/token_manager_client.h" \
    "${pkgdir}/usr/include/chaps/token_manager_client.h"
  install -Dm644 "${srcdir}/work/token_manager_client_mock.h" \
    "${pkgdir}/usr/include/chaps/token_manager_client_mock.h"
  install -Dm644 "${srcdir}/work/token_manager_interface.h" \
    "${pkgdir}/usr/include/chaps/token_manager_interface.h"
  install -Dm644 "${srcdir}/work/pkcs11/cryptoki.h" \
    "${pkgdir}/usr/include/chaps/pkcs11/cryptoki.h"
  install -Dm644 "${srcdir}/work/LICENSE" \
    "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}
