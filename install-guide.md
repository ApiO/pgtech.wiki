### WARNING

Currently, the solution is not fully cross-platform because the compiler project has some windows specifics. Plus, there is only project solution for Visual Studio 2013.

A clean installer will be publish this year I hope and the windows dependency will be removed.

## Windows engine install 

* Download pgtech's sources
* Run pgtech\platform\win32\init.bat
* Install VS Express 2013 for Windows | Windows Desktop, or above
* Run pgtech\platform\win32\pgtech.sln, build Debug & Release

### Engine depencies install


Download [pgtech-libs](https://github.com/ApiO/pgtech-libs) source.

Placer le dossier pgtech-lib au même niveau que le répertoire pgtech.

Run in pgtech-libs:
- pgtech-libs\soloud-20140622\platform\win32\init.bat
- pgtech-libs\glfw-3.0.4\platform\win32\init.bat
- pgtech-libs\sqlite 3.8.1\platform\win32\init.bat
- pgtech-libs\sqlite 3.8.3.1\platform\win32\init.bat
- pgtech-libs\nvtt 2.0.8\platform\win32\init.bat
- pgtech-libs\soloud-20131109\platform\win32\init.bat
- pgtech-libs\imgui\win32\init.bat
- pgtech-libs\Box2D_v2.3.0\Box2D\platform\win32\init.bat
- pgtech-libs\platform\win32\third_party.sln, builder en Debug et Release


**Mettre à jour les lib compilées**

Copier les lib static aux emplacements suivant:
- depuis: pgtech-libs\platform\win32\build
- vers: pgtech\platform\win32\libraries


## New project

* Download [pgetch empty project](https://github.com/ApiO/pgtech-empty-project)
* Open: init.bat and set PGTECH_DIR variable
* Run init.bat

Do the same with compile.bat

* Open tools_config.json
* Edit the upper names with your environement informations

```
#!json

{
        "project_name" : "GAME_NAME",
        "console" : "CONSOLE.EXE",
        "level_editor" : "PGTECH_DIR/pgtech/platform/win32/build/Debug/level_editor.exe",
        "source_path" : "GAME_PATH/resources",
        "data_path" : "GAME_PATH/data",
        "game_path" : "GAME_PATH/code/build/Debug/GAME_NAME.exe"
}
```

Code: rename empty_project
