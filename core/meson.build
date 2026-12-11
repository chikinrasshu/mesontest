core_api_hdr = snippets.symbol_visibility_header(
  'core/api.hpp',
  namespace: 'CORE',
)
install_headers(core_api_hdr, subdir: 'core')

core_inc = include_directories('include')

core_hdr = files(
    'include/core/a.hpp',
)

core_src = files(
    'src/core/a.cpp',
)

core_deps = [
]

core_lib = library('core',
        core_src,
        include_directories: core_inc,
        dependencies: core_deps,
        c_args: ['-DCORE_COMPILATION'],
        gnu_symbol_visibility: 'hidden',
        install: true,
)

core_dep = declare_dependency(
    link_with: [core_lib],
    dependencies: core_deps,
    include_directories: core_inc
)

install_headers(core_hdr, subdir: 'core')
