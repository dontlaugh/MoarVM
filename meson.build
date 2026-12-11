project('MoarVM', 'c',
  version: files('VERSION'),
  license: 'Artistic-2.0',
  meson_version: '>=1.3',
  default_options: [
    'c_std=gnu99,c17',
    'buildtype=release',
    'b_ndebug=if-release',
    'warning_level=2',
    # NQP and Rakudo are told where things are through the backend config
    # (see src/gen/meson.build), so a plain "lib" is fine everywhere.
    'libdir=lib',
  ])

fs = import('fs')
pkg = import('pkgconfig')

cc = meson.get_compiler('c')
cc_id = cc.get_id()
host_os = host_machine.system()
host_cpu = host_machine.cpu_family()

is_windows = host_os == 'windows'
is_msvc = cc.get_argument_syntax() == 'msvc'
is_gcc = cc_id == 'gcc'
is_clang = cc_id == 'clang'
build_shared = get_option('default_library') != 'static'
can_run = meson.can_run_host_binaries()

# The Perl build (Configure.pl) generates these three into the source tree,
# where they would be picked up in preference to the ones generated here.
foreach f : ['src/gen/config.h', 'src/jit/core_templates.h', 'src/jit/x64/tile_pattern.h']
  if fs.exists(f)
    error(f + ' exists in the source tree, left behind by a Configure.pl build.',
      'Remove it (and the other files that build generated) before using Meson:',
      'rm -f src/gen/config.[ch] src/jit/core_templates.h src/jit/x64/tile_pattern.h src/jit/x64/emit.c')
  endif
endforeach

#
# Version: "git describe" where we can, the VERSION file otherwise.
#
version = meson.project_version()
git = find_program('git', required: false)
if git.found() and fs.exists('.git')
  describe = run_command(git, '-C', meson.project_source_root(),
    'describe', '--tags', '--match=20*', check: false)
  if describe.returncode() == 0
    version = describe.stdout().strip()
  endif
endif
version_major = version.split('.')[0]
version_minor = version.split('.').get(1, '0').split('-')[0]
version_patch = version.split('-').get(1, '0')

#
# Directories
#
prefix = get_option('prefix')
bindir = prefix / get_option('bindir')
libdir = prefix / get_option('libdir')
includedir = prefix / get_option('includedir')
mastdir = prefix / get_option('mastdir')

#
# System libraries
#
threads_dep = dependency('threads')
syslibs = []
syslib_names = []
if is_windows
  wanted = ['shell32', 'ws2_32', 'mswsock', 'rpcrt4', 'advapi32', 'psapi',
            'iphlpapi', 'userenv', 'user32', 'bcrypt', 'dbghelp', 'ole32']
elif host_os == 'sunos'
  wanted = ['socket', 'sendfile', 'nsl', 'kstat', 'm', 'rt']
elif host_os == 'aix'
  wanted = ['m', 'rt', 'dl', 'perfstat']
elif host_os in ['freebsd', 'openbsd', 'netbsd', 'dragonfly']
  wanted = ['m', 'kvm']
else
  wanted = ['m', 'rt', 'dl']
endif
foreach name : wanted
  lib = cc.find_library(name, required: false)
  if lib.found()
    syslibs += lib
    syslib_names += name
  endif
endforeach
if not is_windows
  syslib_names += 'pthread'
endif

#
# Compiler flags
#
defs = []
if is_windows
  defs += ['WIN32', 'AO_ASSUME_WINDOWS98']
  if not is_msvc
    defs += '_WIN32_WINNT=0x0602'
  endif
elif host_os == 'darwin'
  defs += '_DARWIN_USE_64_BIT_INODE=1'
elif host_os == 'sunos'
  defs += ['_XOPEN_SOURCE=500', '_XOPEN_SOURCE_EXTENDED=1', '__EXTENSIONS__=1',
           '_POSIX_PTHREAD_SEMANTICS', '_REENTRANT']
elif host_os == 'aix'
  defs += ['_ALL_SOURCE', '_XOPEN_SOURCE=500', '_LINUX_SOURCE_COMPAT']
else
  defs += ['_REENTRANT', '_FILE_OFFSET_BITS=64']
endif
if host_os == 'linux'
  defs += '_GNU_SOURCE'
endif

misc_flags = []
if not is_msvc
  misc_flags += '-fwrapv'
endif
if is_gcc
  misc_flags += cc.get_supported_arguments(
    '-Wno-unused-parameter',
    '-Wno-unused-function',
    '-Wno-missing-braces',
    '-Werror=pointer-arith')
elif is_clang
  misc_flags += cc.get_supported_arguments(
    '-fno-omit-frame-pointer',
    '-fno-optimize-sibling-calls',
    '-Wno-logical-op-parentheses',
    '-Wno-unused-parameter',
    '-Wno-unused-function',
    '-Wno-missing-braces',
    '-Wno-missing-field-initializers',
    '-Wno-null-pointer-subtraction')
elif cc_id == 'intel'
  misc_flags += cc.get_supported_arguments(
    '-Werror=declaration-after-statement',
    '-Werror=pointer-arith',
    '-wd858',
    '-fp-model', 'precise',
    '-fp-model', 'source')
elif is_msvc
  # C11 atomics are still behind a flag in MSVC.
  misc_flags += cc.get_supported_arguments('/experimental:c11atomics')
endif

if get_option('debug')
  defs += 'DEBUG_HELPERS'
endif
if get_option('valgrind')
  defs += 'MVM_VALGRIND_SUPPORT'
endif
if get_option('dtrace')
  defs += 'MVM_DTRACE_SUPPORT'
endif
if get_option('telemeh')
  defs += 'HAVE_TELEMEH'
endif
if host_machine.endian() == 'big'
  # 3rdparty/sha1 needs this, and not every big-endian platform sets it.
  defs += 'WORDS_BIGENDIAN'
endif
if host_os == 'linux' and fs.exists('/proc/sys/fs/binfmt_misc/WSLInterop')
  defs += 'WSL_BASH_ON_WIN'
endif

#
# Dependencies
#
# The ones that exist as system packages are looked up there first, with the
# pinned copy in subprojects/ as the fallback. --wrap-mode=forcefallback (or
# --force-fallback-for=...) always uses the bundled copy, which is what
# Configure.pl did by default; --wrap-mode=nofallback never does.
#
hllincludes = ['moar']

# libuv. MoarVM's fork can spawn a child on a pseudo-terminal; with any other
# libuv we do that ourselves.
uv_dep = dependency('libuv', version: '>=1.0.0')
if uv_dep.type_name() == 'internal'
  hllincludes += 'libuv'
  has_libuv_pty = subproject('libuv').get_variable('has_pty', false)
else
  has_libuv_pty = cc.has_header_symbol('uv.h', 'uv_pty_resize', dependencies: uv_dep)
endif
do_pty_ourself = not has_libuv_pty and not is_windows

tommath_dep = dependency('libtommath')
if tommath_dep.type_name() == 'internal'
  hllincludes += 'libtommath'
endif

nativecall_backend = get_option('nativecall')
if nativecall_backend == 'libffi'
  nativecall_dep = dependency('libffi')
  defs += 'HAVE_LIBFFI'
else
  nativecall_dep = subproject('dyncall').get_variable('dyncall_dep')
  hllincludes += 'dyncall'
endif

# C11 atomics. MoarVM itself can fall back on libatomic_ops, but this build
# does not offer that: every compiler Meson supports has <stdatomic.h>.
stdatomic_probe = '''
  #include <stdatomic.h>
  /* mimalloc relies on behaviour that was buggy in the original C11 spec
   * (see N1807); a compiler that implements C11-as-was fails this. */
  int value(const _Atomic long long *ptr) { return atomic_load(ptr); }
  int main(void) {
      _Atomic long long probe = 42;
      probe -= 6 * 7;
      return value(&probe);
  }
'''
atomic_dep = dependency('', required: false)
has_stdatomic = cc.links(stdatomic_probe, args: misc_flags, name: 'C11 atomics')
if not has_stdatomic
  # On some 32-bit systems, 64-bit atomics need a support library.
  libatomic = cc.find_library('atomic', required: false)
  if libatomic.found() and cc.links(stdatomic_probe, args: misc_flags,
      dependencies: libatomic, name: 'C11 atomics with -latomic')
    has_stdatomic = true
    atomic_dep = libatomic
    syslib_names += 'atomic'
  endif
endif
if not has_stdatomic
  error('MoarVM needs a C compiler with working C11 atomics (<stdatomic.h>).')
endif

mimalloc_dep = dependency('mimalloc',
  required: get_option('mimalloc'),
  allow_fallback: true)
use_mimalloc = mimalloc_dep.found()
if use_mimalloc and mimalloc_dep.type_name() == 'internal'
  hllincludes += 'mimalloc'
endif

# The ZSTD_CStream API only appeared in 1.0.0.
zstd_dep = dependency('libzstd', version: '>=1.0.0', required: get_option('zstd'))
heapsnapshot_format = zstd_dep.found() ? 3 : 2

# These have no system packages to speak of, so are always our own.
cmp_dep = subproject('cmp').get_variable('cmp_dep')
zmij_dep = subproject('zmij').get_variable('zmij_dep')
ffc_dep = subproject('ffc').get_variable('ffc_dep')
rapidhash_dep = subproject('rapidhash').get_variable('rapidhash_dep')
hllincludes += ['zmij', 'ffc.h']

moar_deps = [
  uv_dep,
  tommath_dep,
  nativecall_dep,
  mimalloc_dep,
  zstd_dep,
  cmp_dep,
  zmij_dep,
  ffc_dep,
  rapidhash_dep,
  atomic_dep,
  threads_dep,
  syslibs,
]

#
# Platform and compiler detection, for src/gen/config.h
#
conf = configuration_data()
conf.set('version', version)
conf.set('versionmajor', version_major)
conf.set('versionminor', version_minor)
conf.set('versionpatch', version_patch)

# Attributes
conf.set('noreturnspecifier', is_msvc ? '__declspec(noreturn)' : '')
conf.set('noreturnattribute',
  cc.has_function_attribute('noreturn') ? '__attribute__((noreturn))' : '')
conf.set('formatattribute',
  cc.has_function_attribute('format') ? '__attribute__((format(X, Y, Z)))' : '')
# As a statement attribute, which only GCC is known to be happy with.
conf.set('fallthrough', is_gcc and cc.compiles('''
  int f(int x) {
      switch (x) {
          case 1: x++; __attribute__ ((fallthrough));
          default: x++;
      }
      return x;
  }''', name: 'fallthrough attribute') ? '__attribute__ ((fallthrough));' : '')
conf.set('vectorizerspecifier',
  is_clang ? '_Pragma ("clang loop vectorize(enable)")' : '')

if is_windows or host_os == 'cygwin'
  dllimport = '__declspec(dllimport)'
  dllexport = '__declspec(dllexport)'
  dlllocal = ''
elif cc.has_function_attribute('visibility:default') and cc.has_function_attribute('visibility:hidden')
  dllimport = '__attribute__ ((visibility ("default")))'
  dllexport = '__attribute__ ((visibility ("default")))'
  dlllocal = '__attribute__ ((visibility ("hidden")))'
else
  dllimport = ''
  dllexport = ''
  dlllocal = ''
endif
conf.set('dllimport', dllimport)
conf.set('dllexport', dllexport)
conf.set('dlllocal', dlllocal)

if cc.has_function('__builtin_expect')
  conf.set('expect_likely', '__builtin_expect(!!(condition), 1)')
  conf.set('expect_unlikely', '__builtin_expect(!!(condition), 0)')
  conf.set('expect_condition', '__builtin_expect((condition), (expection))')
else
  conf.set('expect_likely', '(condition)')
  conf.set('expect_unlikely', '(condition)')
  conf.set('expect_condition', '(condition)')
endif

# For GCC and friends prefer __inline__, which still works with -ansi.
if cc.compiles('static __inline__ int f(void) { return 1; } int g(void) { return f(); }',
    name: 'static __inline__')
  static_inline = 'static __inline__'
elif cc.compiles('static inline int f(void) { return 1; } int g(void) { return f(); }',
    name: 'static inline')
  static_inline = 'static inline'
elif cc.compiles('static __inline int f(void) { return 1; } int g(void) { return f(); }',
    name: 'static __inline')
  static_inline = 'static __inline'
else
  static_inline = 'static'
endif
conf.set('static_inline', static_inline)

# Thread local storage. Not probed on Windows, where libuv's API is used.
thread_local = ''
if not is_windows
  foreach keyword : ['_Thread_local', '__thread']
    if thread_local == '' and cc.links('''
        static @0@ int *minion;
        int main(void) { static int one = 1; minion = &one; return *minion - 1; }
        '''.format(keyword),
        dependencies: threads_dep, name: 'thread local storage with ' + keyword)
      thread_local = keyword
    endif
  endforeach
endif
conf.set('has_thread_local', (thread_local != '').to_int())
conf.set('thread_local', thread_local)

booltype = ''
foreach type : ['_Bool', 'bool']
  if booltype == '' and cc.compiles('''
      #include <stdbool.h>
      int main(void) { @0@ foo = false; foo = true; return foo ? 0 : 1; }
      '''.format(type), name: 'boolean type ' + type)
    booltype = type
  endif
endforeach
conf.set('has_booltype', (booltype != '').to_int())
conf.set('booltype', booltype)

conf.set('be', (host_machine.endian() == 'big').to_int())
ptr_size = cc.sizeof('void *')
conf.set('ptr_size', ptr_size)

# Which unaligned reads the CPU lets us get away with. UBSan objects to all
# of them.
unaligned = []
if 'undefined' not in get_option('b_sanitize').split(',')
  if host_cpu in ['x86', 'x86_64']
    unaligned = ['int32', 'int64', 'num64']
  elif host_cpu == 'arm'
    unaligned = ['int32']
  endif
endif
foreach type : ['int32', 'int64', 'num64']
  conf.set('can_unaligned_' + type, (type in unaligned).to_int())
endforeach

# Corner cases of the maths library. These have to be run, so when cross
# compiling assume the best, which so far only old Solaris has not lived up
# to.
libm_probe = files('build/probes/libm.c')
libm_checks = {
  'pow': ['-DPROBE_POW'],
  'log': ['-DPROBE_NEGATIVE', '-DFN=log'],
  'log10': ['-DPROBE_NEGATIVE', '-DFN=log10'],
  'asin': ['-DPROBE_DOMAIN', '-DFN=asin'],
  'acos': ['-DPROBE_DOMAIN', '-DFN=acos'],
}
foreach fn, args : libm_checks
  substandard = false
  if can_run
    result = cc.run(libm_probe, args: args, dependencies: syslibs,
      name: fn + '() handles NaN and Inf corner cases')
    substandard = not (result.compiled() and result.returncode() == 0)
  endif
  conf.set('has_substandard_' + fn, substandard.to_int())
endforeach

foreach macro : ['isinf', 'isnan', 'signbit']
  conf.set('has_' + macro, cc.links('''
    #include <math.h>
    int main(int argc, char **argv) { double d = argc; (void)argv; return @0@(d) ? 1 : 0; }
    '''.format(macro), dependencies: syslibs, name: macro + '()').to_int())
endforeach

# Deliberately never used: sched_yield() is what is recommended these days.
conf.set('has_pthread_yield', 0)
conf.set('has_pthread_setname_np', cc.links('''
  #define _GNU_SOURCE
  #include <pthread.h>
  int main(void) {
      char name[20];
      pthread_setname_np(pthread_self(), "testthread");
      return pthread_getname_np(pthread_self(), name, 20);
  }''', dependencies: threads_dep, name: 'pthread_setname_np()').to_int())
conf.set('has_fn_malloc_trim',
  cc.has_function('malloc_trim', prefix: '#include <malloc.h>').to_int())
conf.set('has_rdtscp', cc.links('''
  #ifdef _MSC_VER
  #include <intrin.h>
  #else
  #include <x86intrin.h>
  #endif
  int main(void) { unsigned int aux; return __rdtscp(&aux) > 1 ? 0 : 1; }
  ''', name: '__rdtscp()').to_int())

conf.set('has_libuv_pty', has_libuv_pty.to_int())
conf.set('do_pty_ourself', do_pty_ourself.to_int())
conf.set('use_mimalloc', use_mimalloc.to_int())
conf.set('use_c11_atomics', 1)
conf.set('translate_newline_output', is_windows.to_int())

# Interpreter dispatch
can_cgoto = cc.compiles('''
  int main(void) {
      void *cgoto_ptr;
      cgoto_ptr = &&cgoto_label;
      goto *cgoto_ptr;
      return 1;
      cgoto_label:
          return 0;
  }''', name: 'computed goto')
use_cgoto = get_option('cgoto').require(can_cgoto,
    error_message: 'the compiler has no computed goto') \
  .disable_auto_if(get_option('tracing')).allowed()

# The JIT
jit_arch = 'NONE'
jit_platform = 'NONE'
jit_supported = ptr_size == 8 and host_cpu == 'x86_64'
use_jit = get_option('jit').require(jit_supported,
  error_message: 'the JIT only supports x86-64').allowed()
if use_jit
  jit_arch = 'X64'
  jit_platform = is_windows ? 'WIN32' : 'POSIX'
  if host_os == 'openbsd' and is_clang
    # RETGUARD breaks the JIT.
    misc_flags += '-fno-ret-protector'
  endif
endif
conf.set('jit_arch', 'MVM_JIT_ARCH_' + jit_arch)
conf.set('jit_platform', 'MVM_JIT_PLATFORM_' + jit_platform)

defs += [
  'MVM_HEAPSNAPSHOT_FORMAT=@0@'.format(heapsnapshot_format),
  'MVM_TRACING=@0@'.format(get_option('tracing').to_int()),
  'MVM_CGOTO=@0@'.format(use_cgoto.to_int()),
]

def_flags = []
foreach d : defs
  def_flags += '-D' + d
endforeach
add_project_arguments(misc_flags + def_flags, language: 'c')

subdir('src')

#
# Maintainer targets
#
# The op tables (src/core/ops.[ch], src/core/oplabels.h, lib/MAST/Ops.nqp)
# are generated from src/core/oplist by a Raku script and checked in. Any
# Raku will do to regenerate them, Raku++ included, with
# "meson compile -C <builddir> update-ops".
raku = find_program('raku', 'rakupp', required: false)
if raku.found()
  run_target('update-ops',
    command: [raku, files('tools/update_ops.raku')])
endif

#
# The rest of what gets installed
#
install_data('lib/MAST/Nodes.nqp', 'lib/MAST/Ops.nqp',
  install_dir: get_option('mastdir'))

if not is_windows
  install_data('tools/libmoar.so-gdb.py', install_dir: get_option('libdir'))
endif

pkg.generate(
  name: 'MoarVM',
  filebase: 'moar',
  description: 'A virtual machine for Rakudo and NQP',
  url: 'http://moarvm.org',
  version: version,
  libraries: libmoar,
  # Like Configure.pl, this goes in share/ rather than next to the library.
  install_dir: get_option('datadir') / 'pkgconfig',
  variables: [
    'package=moar',
    'mastdir=${prefix}' / get_option('mastdir'),
    'moar=${bindir}/moar' + (is_windows ? '.exe' : ''),
  ],
)

dispatch = use_cgoto ? 'computed goto' : 'switch'
if get_option('tracing')
  dispatch = 'tracing'
endif
pty_through = do_pty_ourself ? 'MoarVM' : 'nothing'
if has_libuv_pty
  pty_through = 'libuv'
endif
summary({
  'Version': version,
  'JIT': use_jit ? jit_arch.to_lower() : 'no',
  'Interpreter dispatch': dispatch,
  'NativeCall backend': nativecall_backend,
  'Allocator': use_mimalloc ? 'mimalloc' : 'libc malloc',
  'Heap snapshot format': heapsnapshot_format,
  'Process PTYs through': pty_through,
  'Thread local storage': thread_local != '' ? thread_local : 'libuv',
  'Byte order': host_machine.endian(),
}, section: 'Configuration')

bundled = {}
foreach name, dep : {'libuv': uv_dep, 'libtommath': tommath_dep, 'mimalloc': mimalloc_dep}
  if dep.found()
    bundled += {name: dep.type_name() == 'internal' ? 'bundled' : 'system ' + dep.version()}
  endif
endforeach
summary(bundled, section: 'Libraries')
