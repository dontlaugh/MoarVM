# Meson build for the C implementation of zmij (shortest double-to-string).
project('zmij', 'c',
  license: 'MIT',
  meson_version: '>=1.3',
  default_options: ['c_std=gnu11,c11,c17', 'warning_level=1'])

inc = include_directories('.')

zmij = static_library('zmij', 'zmij.c',
  include_directories: inc,
  pic: true)

zmij_dep = declare_dependency(
  link_with: zmij,
  include_directories: inc)

install_headers('zmij-c.h', subdir: 'zmij')
