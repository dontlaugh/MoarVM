# Meson build for MoarVM's fork of libuv (https://github.com/MoarVM/libuv).
# The fork adds pseudo-terminal support to uv_spawn(), which MoarVM detects
# through the presence of uv_pty_resize() in uv.h.
project('libuv', 'c',
  version: '1.50.0',
  license: 'MIT',
  meson_version: '>=1.3',
  default_options: ['c_std=gnu99,c11', 'warning_level=1'])

cc = meson.get_compiler('c')
host_os = host_machine.system()

sources = files(
  'src/fs-poll.c',
  'src/idna.c',
  'src/inet.c',
  'src/random.c',
  'src/strscpy.c',
  'src/strtok.c',
  'src/thread-common.c',
  'src/threadpool.c',
  'src/timer.c',
  'src/uv-common.c',
  'src/uv-data-getter-setters.c',
  'src/version.c',
)
c_args = []
deps = []

if host_os == 'windows'
  sources += files(
    'src/win/async.c',
    'src/win/core.c',
    'src/win/detect-wakeup.c',
    'src/win/dl.c',
    'src/win/error.c',
    'src/win/fs-event.c',
    'src/win/fs.c',
    'src/win/getaddrinfo.c',
    'src/win/getnameinfo.c',
    'src/win/handle.c',
    'src/win/loop-watcher.c',
    'src/win/pipe.c',
    'src/win/poll.c',
    'src/win/process-stdio.c',
    'src/win/process.c',
    'src/win/signal.c',
    'src/win/snprintf.c',
    'src/win/stream.c',
    'src/win/tcp.c',
    'src/win/thread.c',
    'src/win/tty.c',
    'src/win/udp.c',
    'src/win/util.c',
    'src/win/winapi.c',
    'src/win/winsock.c',
  )
  c_args += ['-DWIN32_LEAN_AND_MEAN', '-D_WIN32_WINNT=0x0A00', '-D_CRT_DECLARE_NONSTDC_NAMES=0']
  foreach l : ['psapi', 'user32', 'advapi32', 'iphlpapi', 'userenv', 'ws2_32', 'dbghelp', 'ole32', 'shell32']
    deps += cc.find_library(l)
  endforeach
else
  sources += files(
    'src/unix/async.c',
    'src/unix/core.c',
    'src/unix/dl.c',
    'src/unix/fs.c',
    'src/unix/getaddrinfo.c',
    'src/unix/getnameinfo.c',
    'src/unix/loop-watcher.c',
    'src/unix/loop.c',
    'src/unix/pipe.c',
    'src/unix/poll.c',
    'src/unix/process.c',
    'src/unix/random-devurandom.c',
    'src/unix/signal.c',
    'src/unix/stream.c',
    'src/unix/tcp.c',
    'src/unix/thread.c',
    'src/unix/tty.c',
    'src/unix/udp.c',
  )
  c_args += ['-D_FILE_OFFSET_BITS=64', '-D_LARGEFILE_SOURCE']
  deps += dependency('threads')
  # The pty support in process.c wants openpty()/forkpty(), which live in
  # libutil on glibc < 2.34 and the BSDs.
  deps += cc.find_library('util', required: false)

  bsd_common = files(
    'src/unix/bsd-ifaddrs.c',
    'src/unix/bsd-proctitle.c',
    'src/unix/kqueue.c',
    'src/unix/posix-hrtime.c',
  )
  if host_os == 'linux'
    sources += files(
      'src/unix/linux.c',
      'src/unix/procfs-exepath.c',
      'src/unix/proctitle.c',
      'src/unix/random-getrandom.c',
      'src/unix/random-sysctl-linux.c',
    )
    c_args += ['-D_GNU_SOURCE', '-D_POSIX_C_SOURCE=200112']
    deps += cc.find_library('dl', required: false)
    deps += cc.find_library('rt', required: false)
  elif host_os == 'darwin'
    sources += files(
      'src/unix/bsd-ifaddrs.c',
      'src/unix/darwin-proctitle.c',
      'src/unix/darwin.c',
      'src/unix/fsevents.c',
      'src/unix/kqueue.c',
      'src/unix/proctitle.c',
      'src/unix/random-getentropy.c',
    )
    c_args += ['-D_DARWIN_UNLIMITED_SELECT=1', '-D_DARWIN_USE_64_BIT_INODE=1']
  elif host_os == 'freebsd' or host_os == 'dragonfly'
    sources += bsd_common + files('src/unix/freebsd.c')
    if host_os == 'freebsd'
      sources += files('src/unix/random-getrandom.c')
    endif
    deps += cc.find_library('kvm', required: false)
  elif host_os == 'openbsd'
    sources += bsd_common + files('src/unix/openbsd.c', 'src/unix/random-getentropy.c')
    deps += cc.find_library('kvm', required: false)
  elif host_os == 'netbsd'
    sources += bsd_common + files('src/unix/netbsd.c')
    deps += cc.find_library('kvm', required: false)
  elif host_os == 'sunos'
    sources += files('src/unix/no-proctitle.c', 'src/unix/sunos.c')
    c_args += ['-D__EXTENSIONS__', '-D_XOPEN_SOURCE=500', '-D_REENTRANT']
    foreach l : ['kstat', 'nsl', 'sendfile', 'socket']
      deps += cc.find_library(l)
    endforeach
  elif host_os == 'aix'
    sources += files('src/unix/aix.c', 'src/unix/aix-common.c')
    c_args += ['-D_ALL_SOURCE', '-D_XOPEN_SOURCE=500', '-D_LINUX_SOURCE_COMPAT', '-D_THREAD_SAFE']
    deps += cc.find_library('perfstat')
  else
    error('libuv: unsupported operating system: ' + host_os)
  endif
endif

inc = include_directories('include')

# For MoarVM: this libuv has uv_process_options_t.pty and uv_pty_resize().
has_pty = true

libuv = static_library('uv', sources,
  c_args: c_args,
  include_directories: [inc, include_directories('src')],
  dependencies: deps,
  pic: true)

libuv_dep = declare_dependency(
  link_with: libuv,
  include_directories: inc,
  dependencies: deps)

# MoarVM tells NQP and Rakudo to look for the bundled headers here.
install_subdir('include',
  install_dir: get_option('includedir') / 'libuv',
  strip_directory: true)
