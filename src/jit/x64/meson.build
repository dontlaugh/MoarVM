dynasm = subproject('dynasm')
jit_deps += dynasm.get_variable('dynasm_dep')

# Tables for the tiler, which picks machine code for expression trees.
tile_pattern_h = custom_target('tile_pattern.h',
  input: 'tile_pattern.tile',
  output: 'tile_pattern.h',
  command: [perl, files('../../../tools/tiler-table-generator.pl'), '-o', '@OUTPUT@', '@INPUT@'],
  depend_files: [
    files('../expr_ops.h', '../../../tools/tiler-table-generator.pl'),
    jit_perl_libs,
  ])

# The machine code emitter, written in DynASM.
emit_c = custom_target('emit.c',
  input: 'emit.dasc',
  output: 'emit.c',
  command: [
    dynasm.get_variable('minilua'), dynasm.get_variable('dynasm_lua'),
    '-D', is_windows ? 'WIN32=1' : 'POSIX=1',
    # emit.dasc includes src/jit/x64/tiles.dasc by its path from the top.
    '-I', meson.project_source_root(),
    '-o', '@OUTPUT@', '@INPUT@',
  ],
  depend_files: [files('tiles.dasc'), dynasm.get_variable('dynasm_scripts')])

jit_sources += files('arch.c')
jit_sources += [emit_c, tile_pattern_h]
