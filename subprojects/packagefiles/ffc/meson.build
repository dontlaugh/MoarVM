# Meson build for ffc.h (header-only C port of fast_float).
project('ffc', 'c',
  license: 'Apache-2.0 OR BSL-1.0 OR MIT',
  meson_version: '>=1.3')

ffc_dep = declare_dependency(include_directories: include_directories('.'))

install_headers('ffc.h', subdir: 'ffc.h')
