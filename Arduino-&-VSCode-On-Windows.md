### Arduino Default Paths

1) `arduino-cli.exe` = `[Arduino IDE]\resources\app\lib\backend\resources\arduino-cli.exe` ***latest***

2) `arduino-cli.yaml` = `%USERPROFILE%\.arduinoIDE\arduino-cli.yaml`

3) `boards` = `%USERPROFILE%\AppData\Local\Arduino15\packages`

4) `libraries` = `%USERPROFILE%\Documents\Arduino\libraries`

### @VSCode - `Arduino Community Edition`

1) `arduino-cli.exe` = `%USERPROFILE%\.vscode\extensions\vscode-arduino.XXX\assets\platform\win32-x64\arduino-cli\arduino-cli.exe` ***v0.31.0***

2) upgrade will broken extension, `0.31.0` still works fine with `[PROJECT]\.vscode\arduino.json, c_cpp_properties.json` (Intelli Sense Gen)

### @VScode - `C/C++` aka `ms-vscode.cpptools`

1) bin = `%USERPROFILE%\.vscode\extensions\ms-vscode.cpptools-1.30.5-win32-x64\bin\`

2) cache = `%USERPROFILE%\AppData\Local\Microsoft\vscode-cpptools\`

3) ***caches take large disk space, clear caches is safe but will SLOOOOW down next compile progress***
