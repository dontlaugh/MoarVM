# Meson build for cmp (MessagePack), as bundled by MoarVM.
project('cmp', 'c',
  license: 'MIT',
  meson_version: '>=1.3',
  default_options: ['c_std=gnu99,c11', 'warning_level=1'])

inc = include_directories('.')

cmp = static_library('cmp', 'cmp.c',
  include_directories: inc,
  pic: true)

cmp_dep = declare_dependency(
  link_with: cmp,
  include_directories: inc)
