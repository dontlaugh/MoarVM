# Meson build for DynASM, as used by MoarVM's JIT. This builds minilua for
# the build machine and exposes what is needed to turn .dasc into .c.
project('dynasm', 'c',
  license: 'MIT',
  meson_version: '>=1.3',
  default_options: ['warning_level=0'])

native_cc = meson.get_compiler('c', native: true)

minilua = executable('minilua', 'minilua.c',
  dependencies: native_cc.find_library('m', required: false),
  native: true)

dynasm_lua = files('dynasm.lua')
dynasm_scripts = files(
  'dasm_arm.lua',
  'dasm_mips.lua',
  'dasm_ppc.lua',
  'dasm_x64.lua',
  'dasm_x86.lua',
)

# Headers included by the generated C.
dynasm_dep = declare_dependency(include_directories: include_directories('.'))
