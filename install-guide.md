### WARNING

Currently, the solution is not fully cross-platform because the compiler project has some windows specifics. Plus, there is only project solution for Visual Studio 2013.

A clean installer will be publish this year I hope and the windows dependency will be removed.

## Windows engine install 

* Download pgtech's sources
* Run pgtech\platform\win32\init.bat
* Install VS Express 2013 for Windows | Windows Desktop, or above
* Run pgtech\platform\win32\pgtech.sln, build Debug & Release


## New project

* Download [pgetch empty project](https://bitbucket.org/Drio/pgtech-empty-project/overview)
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
