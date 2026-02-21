# Arduino Default Paths

- `arduino-cli.exe` = `[Arduino IDE]\resources\app\lib\backend\resources\arduino-cli.exe` ***latest***

- `arduino-cli.yaml` = `%USERPROFILE%\.arduinoIDE\arduino-cli.yaml`

- `boards` = `%USERPROFILE%\AppData\Local\Arduino15\packages`

- `libraries` = `%USERPROFILE%\Documents\Arduino\libraries`

# `Arduino Community Edition`

- `arduino-cli.exe` = `%USERPROFILE%\.vscode\extensions\vscode-arduino.XXX\assets\platform\win32-x64\arduino-cli\arduino-cli.exe` ***v0.31.0***

- upgrade will broken extension, `0.31.0` still works fine with `[PROJECT]\.vscode\arduino.json, c_cpp_properties.json` (Intelli Sense Gen)

# `C/C++` aka `ms-vscode.cpptools`

- bin = `%USERPROFILE%\.vscode\extensions\ms-vscode.cpptools-1.30.5-win32-x64\bin\`

- cache = `%USERPROFILE%\AppData\Local\Microsoft\vscode-cpptools\`

- ***caches take large disk space, clear caches is safe but will SLOOOOW down next compile progress***
