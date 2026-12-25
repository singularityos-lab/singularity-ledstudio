project('singularity-ledstudio', 'c',
  version: '0.1.0',
  meson_version: '>= 0.59.0'
)

i18n = import('i18n')
add_project_arguments('-DGETTEXT_PACKAGE="singularity-ledstudio"', language: 'c')
subdir('po')

foundation_binary = get_option('foundation_binary')

if get_option('legacy_vala')
  add_languages('vala', native: false)

  gtk_dep = dependency('sit-1')
  gee_dep = dependency('gee-0.8')
  json_dep = dependency('json-glib-1.0')

  libsingularity_dep = dependency('singularity-1.0',
    fallback: ['libsingularity', 'libsingularity_dep']
  )

  if not meson.is_subproject() and libsingularity_dep.type_name() == 'internal'
    libsingularity_vapi_dir = join_paths(meson.project_build_root(), 'subprojects', 'libsingularity')
    add_project_arguments(['--vapidir=' + libsingularity_vapi_dir], language: 'vala')
  endif

  executable('singularity-ledstudio',
    files('legacy/src/app.vala', 'legacy/src/ribbon.vala', 'legacy/src/window.vala', 'legacy/src/agent_intents.vala'),
    dependencies: [gtk_dep, gee_dep, json_dep, libsingularity_dep],
    install: true
  )
elif foundation_binary == ''
  foundationc = find_program('foundationc')
  run_command('foundation', 'package', 'prepare', meson.current_source_dir() / 'singularity-ledstudio', check: true)
  custom_target('singularity-ledstudio',
    output: 'singularity-ledstudio',
    command: [foundationc, 'build', meson.current_source_dir() / 'singularity-ledstudio',
              '--backend', 'llvm', '-o', '@OUTPUT@'],
    build_always_stale: true,
    build_by_default: true,
    install: true,
    install_dir: get_option('bindir')
  )
else
  install_data(foundation_binary,
    rename: 'singularity-ledstudio',
    install_mode: 'rwxr-xr-x',
    install_dir: get_option('bindir')
  )
endif

install_data('data/dev.sinty.ledstudio.desktop',
  install_dir: get_option('datadir') / 'applications'
)

install_data('data/icons/dev.sinty.ledstudio.svg',
  install_dir: get_option('datadir') / 'icons' / 'hicolor' / 'scalable' / 'apps'
)

iride = find_program('iride', required: get_option('iride'))
if iride.found()
  custom_target('iride-icon',
    input: 'data/icons/iride/iride.json',
    output: 'dev.sinty.ledstudio.iride',
    depend_files: files(
      'data/icons/iride/layers/000.svg',
      'data/icons/iride/layers/001.svg',
      'data/icons/iride/layers/002.svg',
      'data/icons/iride/layers/003.svg',
      'data/icons/iride/layers/004.svg',
      'data/icons/iride/layers/005.svg',
      'data/icons/iride/layers/006.svg',
      'data/icons/iride/layers/007.svg',
      'data/icons/iride/layers/008.svg',
      'data/icons/iride/layers/009.svg',
      'data/icons/iride/layers/010.svg',
      'data/icons/iride/layers/011.svg',
      'data/icons/iride/layers/012.svg',
      'data/icons/iride/layers/013.svg',
      'data/icons/iride/layers/014.svg',
      'data/icons/iride/layers/015.svg',
      'data/icons/iride/layers/016.svg',
      'data/icons/iride/layers/017.svg',
      'data/icons/iride/layers/018.svg',
      'data/icons/iride/layers/019.svg',
      'data/icons/iride/layers/020.svg',
      'data/icons/iride/layers/021.svg',
      'data/icons/iride/layers/022.svg',
      'data/icons/iride/layers/023.svg',
      'data/icons/iride/layers/024.svg',
      'data/icons/iride/layers/025.svg',
      'data/icons/iride/layers/026.svg',
      'data/icons/iride/layers/027.svg',
      'data/icons/iride/layers/028.svg',
      'data/icons/iride/layers/029.svg',
      'data/icons/iride/layers/030.svg',
      'data/icons/iride/layers/031.svg',
      'data/icons/iride/layers/032.svg',
      'data/icons/iride/layers/033.svg',
      'data/icons/iride/layers/034.svg',
      'data/icons/iride/layers/035.svg',
      'data/icons/iride/layers/036.svg',
      'data/icons/iride/layers/037.svg',
      'data/icons/iride/layers/038.svg',
      'data/icons/iride/layers/039.svg',
      'data/icons/iride/layers/040.svg',
      'data/icons/iride/layers/041.svg',
      'data/icons/iride/layers/042.svg',
      'data/icons/iride/layers/043.svg',
      'data/icons/iride/layers/044.svg',
      'data/icons/iride/layers/045.svg',
      'data/icons/iride/layers/046.svg',
      'data/icons/iride/layers/047.svg',
      'data/icons/iride/layers/048.svg',
      'data/icons/iride/layers/049.svg',
      'data/icons/iride/layers/050.svg',
      'data/icons/iride/layers/051.svg',
      'data/icons/iride/layers/052.svg',
      'data/icons/iride/layers/053.svg',
      'data/icons/iride/layers/054.svg',
      'data/icons/iride/layers/055.svg',
      'data/icons/iride/layers/056.svg',
      'data/icons/iride/layers/057.svg',
      'data/icons/iride/layers/058.svg',
      'data/icons/iride/layers/059.svg',
      'data/icons/iride/layers/060.svg',
      'data/icons/iride/layers/061.svg',
      'data/icons/iride/layers/062.svg',
      'data/icons/iride/layers/063.svg',
      'data/icons/iride/layers/064.svg',
      'data/icons/iride/layers/065.svg',
      'data/icons/iride/layers/066.svg',
      'data/icons/iride/layers/067.svg',
      'data/icons/iride/layers/068.svg',
      'data/icons/iride/layers/069.svg',
      'data/icons/iride/layers/070.svg',
      'data/icons/iride/layers/071.svg',
      'data/icons/iride/layers/072.svg',
      'data/icons/iride/layers/073.svg',
      'data/icons/iride/layers/074.svg',
      'data/icons/iride/layers/075.svg',
      'data/icons/iride/layers/076.svg',
      'data/icons/iride/layers/077.svg',
      'data/icons/iride/layers/078.svg',
      'data/icons/iride/layers/079.svg',
      'data/icons/iride/layers/080.svg',
      'data/icons/iride/layers/081.svg',
      'data/icons/iride/layers/082.svg',
      'data/icons/iride/layers/083.svg',
      'data/icons/iride/layers/084.svg',
      'data/icons/iride/layers/085.svg',
      'data/icons/iride/layers/086.svg',
      'data/icons/iride/layers/087.svg',
      'data/icons/iride/layers/088.svg',
      'data/icons/iride/layers/089.svg',
      'data/icons/iride/layers/090.svg',
      'data/icons/iride/layers/091.svg',
      'data/icons/iride/layers/092.svg',
      'data/icons/iride/layers/093.svg',
      'data/icons/iride/layers/094.svg',
      'data/icons/iride/layers/095.svg',
      'data/icons/iride/layers/096.svg',
      'data/icons/iride/layers/097.svg',
      'data/icons/iride/layers/098.svg',
      'data/icons/iride/layers/099.svg',
      'data/icons/iride/layers/100.svg',
      'data/icons/iride/layers/101.svg',
      'data/icons/iride/layers/102.svg',
      'data/icons/iride/layers/103.svg',
      'data/icons/iride/layers/104.svg',
      'data/icons/iride/layers/105.svg',
      'data/icons/iride/layers/106.svg',
      'data/icons/iride/layers/107.svg',
      'data/icons/iride/layers/108.svg',
      'data/icons/iride/layers/109.svg',
      'data/icons/iride/layers/110.svg',
      'data/icons/iride/layers/111.svg',
      'data/icons/iride/layers/112.svg',
      'data/icons/iride/layers/113.svg',
      'data/icons/iride/layers/114.svg',
      'data/icons/iride/layers/115.svg',
      'data/icons/iride/layers/116.svg',
      'data/icons/iride/layers/117.svg',
      'data/icons/iride/layers/118.svg',
      'data/icons/iride/layers/119.svg',
      'data/icons/iride/layers/120.svg',
      'data/icons/iride/layers/121.svg',
      'data/icons/iride/layers/122.svg',
      'data/icons/iride/layers/123.svg',
      'data/icons/iride/layers/124.svg',
      'data/icons/iride/layers/125.svg',
      'data/icons/iride/layers/126.svg',
      'data/icons/iride/layers/127.svg',
      'data/icons/iride/layers/128.svg',
      'data/icons/iride/layers/129.svg',
      'data/icons/iride/layers/130.svg',
      'data/icons/iride/layers/131.svg',
      'data/icons/iride/layers/132.svg',
      'data/icons/iride/layers/133.svg',
      'data/icons/iride/layers/134.svg',
      'data/icons/iride/layers/135.svg',
      'data/icons/iride/layers/136.svg',
      'data/icons/iride/layers/137.svg',
      'data/icons/iride/layers/138.svg',
      'data/icons/iride/layers/139.svg',
      'data/icons/iride/layers/140.svg',
      'data/icons/iride/layers/141.svg',
      'data/icons/iride/layers/142.svg',
      'data/icons/iride/layers/143.svg',
      'data/icons/iride/layers/144.svg',
      'data/icons/iride/layers/145.svg',
      'data/icons/iride/layers/146.svg',
      'data/icons/iride/layers/147.svg',
      'data/icons/iride/layers/148.svg',
      'data/icons/iride/layers/149.svg',
      'data/icons/iride/layers/150.svg',
      'data/icons/iride/layers/151.svg',
      'data/icons/iride/layers/152.svg',
      'data/icons/iride/layers/153.svg',
      'data/icons/iride/layers/154.svg',
      'data/icons/iride/layers/155.svg',
      'data/icons/iride/layers/156.svg',
      'data/icons/iride/layers/157.svg',
      'data/icons/iride/layers/158.svg',
      'data/icons/iride/layers/159.svg',
    ),
    command: [iride, 'build', meson.current_source_dir() / 'data' / 'icons' / 'iride', '@OUTPUT@'],
    install: true,
    install_dir: get_option('datadir') / 'icons' / 'hicolor' / 'scalable' / 'apps'
  )
endif

install_subdir('guide/C',
  install_dir: get_option('datadir') / 'singularity' / 'help'
)
