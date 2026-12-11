# Meson build for rapidhash (header-only).
project('rapidhash', 'c',
  license: 'MIT',
  meson_version: '>=1.3')

# MoarVM includes this as "rapidhash/rapidhash.h", so present the header
# under that name in the build directory.
subdir('include/rapidhash')

rapidhash_dep = declare_dependency(
  sources: rapidhash_h,
  include_directories: include_directories('include'))
