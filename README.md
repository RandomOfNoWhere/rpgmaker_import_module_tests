# RPG Maker Import Module Tests

Autowork tests for the Blazium `rpgmaker_import` editor module.

Recognizes tiny RPG Maker MV and MZ projects and writes project.godot for the edition that was requested.

RPG Maker, including RPG Maker MV and RPG Maker MZ, is a trademark of Gotcha Gotcha Games Inc. Blazium is not affiliated with, sponsored by, or endorsed by Gotcha Gotcha Games Inc. or KADOKAWA.

## Run locally

Build an editor from `RandomOfNoWhere/blazium` branch `import-rpgmaker`:

```bash
python -m SCons platform=linuxbsd target=editor debug_symbols=no tests=no module_autowork_enabled=yes module_rpgmaker_import_enabled=yes -j$(nproc)
```

From this folder:

```bash
../blazium/bin/blazium.linuxbsd.editor.x86_64 --headless --editor --path . -s run_tests.gd
```

`--editor` is required. The importer registers when the editor starts, and the tests call `ProjectImportService`.

The released Blazium 0.9.83 editor does not contain this module. CI builds `import-rpgmaker` from https://github.com/RandomOfNoWhere/blazium. That branch is the Godot 4.3 line (`blazium-dev` plus the import commits). The Godot 4.8 line does not have this module yet.
