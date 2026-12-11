jit_sources = []
jit_deps = []

if not use_jit
  jit_sources += files('stub.c')
  subdir_done()
endif

# The expression template and tile table compilers are still Perl.
perl = find_program('perl')
jit_perl_libs = files(
  '../../tools/lib/sexpr.pm',
  '../../tools/lib/expr_ops.pm',
  '../../tools/lib/oplist.pm',
)

# Expression templates for each op that the JIT can compile.
core_templates_h = custom_target('core_templates.h',
  input: 'core_templates.expr',
  output: 'core_templates.h',
  command: [perl, files('../../tools/expr-template-compiler.pl'), '-o', '@OUTPUT@', '@INPUT@'],
  depend_files: [
    files('macro.expr', 'expr_ops.h', '../core/oplist', '../../tools/expr-template-compiler.pl'),
    jit_perl_libs,
  ])

subdir('x64')

jit_sources += files(
  'graph.c',
  'label.c',
  'compile.c',
  'dump.c',
  'expr.c',
  'tile.c',
  'linear_scan.c',
  'interface.c',
)
jit_sources += core_templates_h
