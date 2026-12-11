# Meson build for dyncall, as bundled by MoarVM for NativeCall.
# Builds the three static libraries dyncall_s, dyncallback_s and dynload_s.
project('dyncall', 'c',
  version: '1.1',
  license: 'ISC',
  meson_version: '>=1.3',
  default_options: ['c_std=gnu99,c11', 'warning_level=0'])

cc = meson.get_compiler('c')

if cc.get_argument_syntax() == 'msvc'
  # The MSVC build needs the MASM sources (dyncall_call_*_generic_masm.asm).
  error('dyncall: building with MSVC is not supported by this Meson build yet; use -Dnativecall=libffi')
endif

# The .S files select the right architecture themselves through the C
# preprocessor (see dyncall_macros.h), so there is nothing to detect here.

inc = include_directories('dyncall', 'dyncallback', 'dynload')

dyncall_s = static_library('dyncall_s',
  'dyncall/dyncall_call.S',
  'dyncall/dyncall_vector.c',
  'dyncall/dyncall_struct.c',
  'dyncall/dyncall_api.c',
  'dyncall/dyncall_callvm.c',
  'dyncall/dyncall_callvm_base.c',
  'dyncall/dyncall_callf.c',
  include_directories: inc,
  pic: true)

dyncallback_s = static_library('dyncallback_s',
  'dyncallback/dyncall_callback_arch.S',
  'dyncallback/dyncall_thunk.c',
  'dyncallback/dyncall_alloc_wx.c',
  'dyncallback/dyncall_args.c',
  'dyncallback/dyncall_callback.c',
  include_directories: inc,
  pic: true)

dl_dep = cc.find_library('dl', required: false)

dynload_s = static_library('dynload_s',
  'dynload/dynload.c',
  'dynload/dynload_syms.c',
  include_directories: inc,
  dependencies: dl_dep,
  pic: true)

dyncall_dep = declare_dependency(
  link_with: [dyncall_s, dyncallback_s, dynload_s],
  include_directories: inc,
  dependencies: dl_dep)

install_headers(
  'dyncall/dyncall.h',
  'dyncall/dyncall_alloc.h',
  'dyncallback/dyncall_alloc_wx.h',
  'dyncallback/dyncall_args.h',
  'dyncallback/dyncall_args_arm32.h',
  'dyncallback/dyncall_args_mips.h',
  'dyncallback/dyncall_args_ppc32.h',
  'dyncallback/dyncall_args_ppc64.h',
  'dyncallback/dyncall_args_sparc32.h',
  'dyncallback/dyncall_args_sparc64.h',
  'dyncallback/dyncall_args_x64.h',
  'dyncallback/dyncall_args_x86.h',
  'dyncall/dyncall_call_arm32_arm.h',
  'dyncall/dyncall_call_arm32_arm_armhf.h',
  'dyncall/dyncall_call_arm32_thumb.h',
  'dyncall/dyncall_call_arm64.h',
  'dyncall/dyncall_call_mips.h',
  'dyncall/dyncall_call_mips_eabi.h',
  'dyncall/dyncall_call_mips_n32.h',
  'dyncall/dyncall_call_mips_n64.h',
  'dyncall/dyncall_call_mips_o32.h',
  'dyncall/dyncall_call_ppc32.h',
  'dyncall/dyncall_call_ppc64.h',
  'dyncall/dyncall_call_sparc.h',
  'dyncall/dyncall_call_sparc64.h',
  'dyncall/dyncall_call_x64.h',
  'dyncall/dyncall_call_x86.h',
  'dyncallback/dyncall_callback.h',
  'dyncall/dyncall_callf.h',
  'dyncall/dyncall_callvm.h',
  'dyncall/dyncall_callvm_arm32_arm.h',
  'dyncall/dyncall_callvm_arm32_arm_armhf.h',
  'dyncall/dyncall_callvm_arm32_thumb.h',
  'dyncall/dyncall_callvm_arm64.h',
  'dyncall/dyncall_callvm_mips.h',
  'dyncall/dyncall_callvm_mips_eabi.h',
  'dyncall/dyncall_callvm_mips_n32.h',
  'dyncall/dyncall_callvm_mips_n64.h',
  'dyncall/dyncall_callvm_mips_o32.h',
  'dyncall/dyncall_callvm_ppc32.h',
  'dyncall/dyncall_callvm_ppc64.h',
  'dyncall/dyncall_callvm_sparc.h',
  'dyncall/dyncall_callvm_sparc64.h',
  'dyncall/dyncall_callvm_x64.h',
  'dyncall/dyncall_callvm_x86.h',
  'dyncall/dyncall_config.h',
  'dyncall/dyncall_macros.h',
  'dyncall/dyncall_signature.h',
  'dyncall/dyncall_struct.h',
  'dyncallback/dyncall_thunk.h',
  'dyncallback/dyncall_thunk_arm32.h',
  'dyncallback/dyncall_thunk_arm64.h',
  'dyncallback/dyncall_thunk_mips.h',
  'dyncallback/dyncall_thunk_mips64.h',
  'dyncallback/dyncall_thunk_ppc32.h',
  'dyncallback/dyncall_thunk_ppc64.h',
  'dyncallback/dyncall_thunk_sparc32.h',
  'dyncallback/dyncall_thunk_sparc64.h',
  'dyncallback/dyncall_thunk_x64.h',
  'dyncallback/dyncall_thunk_x86.h',
  'dyncall/dyncall_types.h',
  'dyncall/dyncall_utils.h',
  'dyncall/dyncall_value.h',
  'dyncall/dyncall_vector.h',
  'dynload/dynload.h',
  'dynload/dynload_alloc.h',
  subdir: 'dyncall')
