# Installation

Make sure you have at least JDK 8. You can download it [here](https://adoptopenjdk.net/releases.html).

Clone the project :
`git clone https://github.com/ValentinJDT/EmptyTerminal-App.git`

Check if you have the latest version of the EventAPI and API dependencies, but I update them when I push a new version.

Congrats, you are ready to use it !

# Build

Build the project:
`gradlew build`

Get the jar file:
`gradlew jar`

Find the jar file in `build/libs/EmptyTerminal-*.jar`.

# Deploy it

You want to run it ?
Copy the jar file from ``build/libs` where you want and follow one of these steps !

### Inline command

Basically : `java -jar <jar-file> [working directory]`<br>
You can specify a custom working directory if you don't want to work in current jar directory.
This value can be changed when terminal is running.

You can create a batch file in same directory and put these two lines :
```batch
@echo off
java -jar <jar-file> [working directory]
```

You just have to execute it.

### Windows Terminal Profile

```JSON
{
  "commandline": "java -jar EmptyTerminal-<version>.jar [working-directory]",
  "elevate": true, // optional
  "guid": "{7b33327f-3e51-423a-8478-91203864abf8}",
  "hidden": false,
  "name": "EmptyTerminal",
  "startingDirectory": "<define jar directory else you can't load addons>"
}
```
This is an extract of the settings.json of WindowsTerminal located at :<br>
`%LOCALAPPDATA%/Packages/Microsoft.WindowsTerminal_8wekyb3d8bbwe/LocalState`<br>
or<br>
`%LOCALAPPDATA%/Packages/Microsoft.WindowsTerminalPreview_8wekyb3d8bbwe/LocalState`<br>
This directory path can be different if you have another version.

### Please note: this terminal was only designed for Windows
You can change the default working directory function to match with your OS.