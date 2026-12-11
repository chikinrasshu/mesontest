editor_inc = include_directories('include')

editor_hdr = files(
    'include/editor/editor.hpp'
)

editor_src = files(
    'src/editor/editor.cpp',
    'src/editor/main.cpp'
)

editor_deps = [
    core_dep,
]

executable('editor',
    editor_src,
    include_directories: editor_inc,
    dependencies: editor_deps,
    c_args: [
    ],
    gnu_symbol_visibility: 'hidden',
    install: true,
)

install_headers(editor_hdr, subdir: 'editor')
