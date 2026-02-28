# How to compile Caduq
## 1. Edit CMakeUserPresets.json-template
Do not modify CMakePresets.json or CMakeLists.txt. The only file to modify is CMakeUserPresets.json (You have to delete the -template at the end to make it effective). In this file modify your presets to your liking.
## 2. Build it with the following commands:
1. `cmake --preset debug` or `cmake --preset release` to make the bin folder
2. `cmake --build --preset debug` or `cmake --build --preset release` to build the project