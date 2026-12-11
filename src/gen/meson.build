# src/gen/config.h: what was detected about the compiler and platform.
# The template is shared with Configure.pl.
config_h = configure_file(
  input: '../../build/config.h.in',
  output: 'config.h',
  configuration: conf,
  install: true,
  install_dir: get_option('includedir') / 'moar' / 'gen')

# Configure.pl also puts a copy here.
install_data(config_h, install_dir: get_option('includedir') / 'moar')

# src/gen/config.c: the "backend config", a hash of strings that NQP and
# Rakudo read at build time (nqp::backendconfig()) to find out where MoarVM
# is installed and how to compile and link C against it.
#
# Configure.pl dumps every variable it has in here, Makefile fragments
# included. This is the subset that describes the result rather than the
# build.
cc_cmd = ' '.join(cc.cmd_array())

opt_flags = []
if get_option('optimization') != 'plain'
  opt_flags += (is_msvc ? '/O' : '-O') + get_option('optimization')
endif
if get_option('b_ndebug') == 'true' or (get_option('b_ndebug') == 'if-release' and get_option('buildtype') == 'release')
  opt_flags += (is_msvc ? '/D' : '-D') + 'NDEBUG'
endif
debug_flags = []
if get_option('debug')
  debug_flags += is_msvc ? '/Zi' : '-g'
endif

if is_msvc
  toolchain = {
    'ccswitch': '/c', 'ccout': '/Fo', 'ccinc': '/I', 'ccincsystem': '/I', 'ccdef': '/D',
    'cppswitch': '/P', 'cppout': '/Fi', 'asmswitch': '/c /FAs', 'asmout': '/Fa', 'objout': '/Fo',
    'ld': 'link', 'ldout': '/out:', 'lddir': '/libpath:', 'ldusr': '%s.lib', 'ldsys': '%s.lib',
    'ldimp': '%s.dll.lib', 'ccshared': '', 'ldshared': '/dll',
    'ldrpath': '', 'ldrpath_relocatable': '',
    'moarshared_norelocatable': '/implib:moar.dll.lib', 'moarshared_relocatable': '/implib:moar.dll.lib',
    'obj': '.obj', 'lib': '%s.lib', 'dll': '%s.dll', 'asm': '.asm', 'exe': '.exe',
    'ar': 'lib', 'arflags': '/nologo', 'arout': '/out:', 'as': 'ml64',
    'make': 'nmake', 'mkflags': '/nologo', 'sharedlib': 'moar.dll.lib',
    'sh': 'cmd', 'cat': 'type', 'rm': 'del', 'nul': 'NUL',
  }
else
  toolchain = {
    'ccswitch': '-c', 'ccout': '-o ', 'ccinc': '-I', 'ccincsystem': '-isystem', 'ccdef': '-D',
    'cppswitch': '-E', 'cppout': '> ', 'asmswitch': '-S', 'asmout': '-o ', 'objout': '-o ',
    'ld': cc_cmd, 'ldout': '-o ', 'lddir': '-L', 'ldusr': '-l%s', 'ldsys': '-l%s',
    'ldimp': '', 'ccshared': '-fPIC', 'ldshared': '-shared -fPIC',
    'ldrpath': '-Wl,-rpath,"/' + libdir + '"',
    'ldrpath_relocatable': '-Wl,-z,origin,-rpath,\'$$ORIGIN/../lib\'',
    'moarshared_norelocatable': '', 'moarshared_relocatable': '',
    'obj': '.o', 'lib': 'lib%s.a', 'dll': 'lib%s.so', 'asm': '.s', 'exe': '',
    'ar': 'ar', 'arflags': 'rcs', 'arout': '', 'as': 'as',
    'make': 'make', 'mkflags': '', 'sharedlib': '',
    'sh': '/bin/sh', 'cat': 'cat', 'rm': 'rm -f', 'nul': '/dev/null',
  }
  if host_os == 'darwin'
    toolchain += {
      'dll': 'lib%s.dylib', 'ccshared': '', 'ldshared': '-dynamiclib',
      'moarshared_norelocatable': '-install_name "' + libdir + '/libmoar.dylib"',
      'moarshared_relocatable': '-install_name @rpath/libmoar.dylib',
      'ldrpath_relocatable': '-Wl,-rpath,@executable_path/../lib',
    }
  elif is_windows
    toolchain += {
      'dll': '%s.dll', 'ldimp': '-l%s.dll', 'ccshared': '', 'exe': '.exe',
      'ldshared': '-shared -Wl,--out-implib,lib$(notdir $@).a -lbcrypt',
      'ldrpath': '', 'ldrpath_relocatable': '', 'sharedlib': 'libmoar.dll.a', 'make': 'gmake',
    }
  elif host_os == 'aix'
    toolchain += {
      'ldrpath': '-L"/' + libdir + '"', 'ldrpath_relocatable': '-L"/' + libdir + '"',
    }
  elif host_os in ['freebsd', 'openbsd', 'netbsd', 'dragonfly']
    toolchain += {'make': 'gmake'}
  endif
endif

# What Configure.pl called the operating system ("os"), and what Perl does
# ("osname"), where Meson has a different name for it.
os_names = {
  'windows': [is_msvc ? 'win32' : 'mingw32', 'MSWin32'],
  'sunos': ['solaris', 'solaris'],
}

ccshared = build_shared ? toolchain['ccshared'] : ''
cflags = misc_flags + opt_flags + debug_flags + def_flags
if ccshared != ''
  cflags += ccshared
endif

ldflags = opt_flags + debug_flags
moarshared = ''
if build_shared and prefix != '/usr'
  if get_option('relocatable')
    ldrpath = toolchain['ldrpath_relocatable']
    moarshared = toolchain['moarshared_relocatable']
  else
    ldrpath = toolchain['ldrpath']
    moarshared = toolchain['moarshared_norelocatable']
  endif
  if ldrpath != ''
    ldflags += ldrpath
  endif
endif

ldlibs = []
foreach name : syslib_names
  ldlibs += toolchain['ldsys'].replace('%s', name)
endforeach

moarlib = toolchain['lib'].replace('%s', 'moar')
moardll = toolchain['dll'].replace('%s', 'moar')
if build_shared
  ldimp = toolchain['ldimp'] != '' ? toolchain['ldimp'] : toolchain['ldusr']
  mainlibs = toolchain['lddir'] + '. ' + ldimp.replace('%s', 'moar')
else
  mainlibs = moarlib + ' ' + ' '.join(ldlibs)
endif

backend_config = toolchain + {
  'name': 'moar',
  'version': version,
  'versionmajor': version_major,
  'versionminor': version_minor,
  'versionpatch': version_patch,
  'prefix': prefix,
  'bindir': bindir,
  'libdir': libdir,
  'mastdir': mastdir,
  'os': os_names.get(host_os, [host_os])[0],
  'osname': os_names.get(host_os, [host_os, host_os])[1],
  'be': (host_machine.endian() == 'big').to_int().to_string(),
  'ptr_size': ptr_size.to_string(),
  'cc': cc_cmd,
  'ccshared': ccshared,
  'ccmiscflags': ' '.join(misc_flags),
  'ccoptiflags': ' '.join(opt_flags),
  'ccdebugflags': ' '.join(debug_flags),
  'ccdefflags': ' '.join(def_flags),
  'cflags': ' '.join(cflags),
  'cincludes': '',
  'lincludes': '',
  'ldmiscflags': '',
  'ldoptiflags': ' '.join(opt_flags),
  'lddebugflags': ' '.join(debug_flags),
  'ldflags': ' '.join(ldflags),
  'ldlibs': ' '.join(ldlibs),
  'objflags': build_shared ? ' '.join([toolchain['ccdef'] + 'MVM_BUILD_SHARED', ccshared]).strip() : '',
  'mainflags': build_shared ? toolchain['ccdef'] + 'MVM_SHARED' : '',
  'mainlibs': mainlibs,
  'moar': build_shared ? moardll : moarlib,
  'moarlib': moarlib,
  'moardll': moardll,
  'moarshared': moarshared,
  'impinst': build_shared ? toolchain['sharedlib'] : '',
  'staticlib': '',
  'hllincludes': ' '.join(hllincludes),
  'nativecall_backend': nativecall_backend,
  'heapsnapformat': heapsnapshot_format.to_string(),
  'static_inline': static_inline,
  'thread_local': thread_local,
  'booltype': booltype,
  'dllimport': dllimport,
  'dllexport': dllexport,
  'dlllocal': dlllocal,
  'jit_arch': 'MVM_JIT_ARCH_' + jit_arch,
  'jit_platform': 'MVM_JIT_PLATFORM_' + jit_platform,
  'cancgoto': can_cgoto.to_int().to_string(),
  'has_libuv_pty': has_libuv_pty.to_int().to_string(),
  'do_pty_ourself': do_pty_ourself.to_int().to_string(),
  'use_mimalloc': use_mimalloc.to_int().to_string(),
  'use_c11_atomics': '1',
  'translate_newline_output': is_windows.to_int().to_string(),
  'crossconf': '',
  'config': '',
  'buildsystem': 'meson',
}

entries = []
foreach key, value : backend_config
  entries += '        add_entry(tc, config, "@0@", "@1@");'.format(
    key, value.replace('\\', '\\\\').replace('"', '\\"'))
endforeach

config_c = configure_file(
  input: '../../build/config.c.in',
  output: 'config.c',
  configuration: {'backendconfig': '\n'.join(entries)})
