# Calculator

A JavaFX desktop calculator with a button grid. It handles addition, subtraction, multiplication, and division with the usual operator precedence, plus square root, square, reciprocal, and sine, cosine, and tangent in degrees.

This is a small learning project. Input is buttons only (the display is read-only), and there is no history, memory, or percent key. `C` clears everything, and `CE` deletes the last character entered. Dividing by zero shows `Error`.

## Build and run

You need a JDK (17 or newer) and the [JavaFX SDK](https://openjfx.io/) for your
operating system. There is no Maven or Gradle build file in this repository,
so compile and run it directly with `javac` and `java`.

Set `PATH_TO_FX` to the `lib` folder of your JavaFX SDK, then run these
commands from the root of this repository.

Windows (PowerShell):

```powershell
$env:PATH_TO_FX = "C:\path\to\javafx-sdk\lib"
javac --module-path $env:PATH_TO_FX --add-modules javafx.controls -d out Calculator\src\application\Main.java
Copy-Item Calculator\src\application\main.css out\application\
java --module-path $env:PATH_TO_FX --add-modules javafx.controls -cp out application.Main
```

macOS or Linux:

```bash
export PATH_TO_FX=/path/to/javafx-sdk/lib
javac --module-path "$PATH_TO_FX" --add-modules javafx.controls -d out Calculator/src/application/Main.java
cp Calculator/src/application/main.css out/application/
java --module-path "$PATH_TO_FX" --add-modules javafx.controls -cp out application.Main
```

The copy step puts the stylesheet next to the compiled classes, where the app loads it from at startup.

## Project layout

- `Calculator/src/application/Main.java` - the whole app: the button grid, input handling, and the expression parser.
- `Calculator/src/application/main.css` - display and button styling.
