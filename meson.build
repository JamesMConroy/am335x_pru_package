project('libprussdrv', 'c')

subdir('pru_sw/app_loader/')

libprussdrv = library('simple',
  app_loader_sources,
  include_directories : app_loader_include,
  install : true)

libprussdrv_dep = declare_dependency(include_directories : app_loader_include, link_with : libprussdrv)

# Build pasm assembler
pasm_sources = files(
  'pru_sw/utils/pasm_source/pasm.c',
  'pru_sw/utils/pasm_source/pasmpp.c',
  'pru_sw/utils/pasm_source/pasmexp.c',
  'pru_sw/utils/pasm_source/pasmop.c',
  'pru_sw/utils/pasm_source/pasmdot.c',
  'pru_sw/utils/pasm_source/pasmstruct.c',
  'pru_sw/utils/pasm_source/pasmmacro.c',
  'pru_sw/utils/pasm_source/path_utils.c'
)

pasm_exe = executable(
  'pasm',
  pasm_sources,
  c_args: ['-Wall', '-D_UNIX_', '-D_GNU_SOURCE'],
  install: true
)
