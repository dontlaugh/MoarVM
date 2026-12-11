# Meson build for mimalloc, as bundled by MoarVM: the single translation
# unit src/static.c, built as a static library.
project('mimalloc', 'c',
  license: 'MIT',
  meson_version: '>=1.3',
  default_options: ['c_std=gnu11,c11,c17', 'warning_level=0'])

cc = meson.get_compiler('c')

deps = [dependency('threads')]
if host_machine.system() == 'windows'
  foreach l : ['psapi', 'shell32', 'user32', 'advapi32', 'bcrypt']
    deps += cc.find_library(l)
  endforeach
else
  deps += cc.find_library('rt', required: false)
  deps += cc.find_library('atomic', required: false)
endif

inc = include_directories('include')

mimalloc = static_library('mimalloc', 'src/static.c',
  include_directories: inc,
  dependencies: deps,
  pic: true)

mimalloc_dep = declare_dependency(
  link_with: mimalloc,
  include_directories: inc,
  dependencies: deps)

install_headers(
  'include/mimalloc.h',
  'include/mimalloc-new-delete.h',
  'include/mimalloc-override.h',
  'include/mimalloc-profile.h',
  'include/mimalloc-stats.h',
  subdir: 'mimalloc')
