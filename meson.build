project('libprussdrv', 'c')

subdir('pru_sw/app_loader/')

libprussdrv = library('simple',
  app_loader_sources,
  include_directories : app_loader_include,
  install : true)

libprussdrv_dep = declare_dependency(include_directories : app_loader_include, link_with : libprussdrv)
