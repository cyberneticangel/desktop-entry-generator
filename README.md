# Desktop Entry Generator

Create a Linux `.desktop` launcher and an icon from the path to an executable. The tool works offline and supports native binaries, executable scripts, and AppImages. It does not run the executable while generating the launcher.

## Quick start

Requires Linux and Python 3. No Python packages are needed.

```sh
git clone https://github.com/cyberneticangel/desktop-entry-generator.git
cd desktop-entry-generator
./desktop-file-generator /path/to/my-app --name "My App" --output-dir ./launchers
```

This creates `launchers/my-app.desktop` and `launchers/my-app.svg` and prints both paths. The SVG uses the app's initials. If you omit `--output-dir`, both files are written to the current directory.

## Usage examples

### Add an AppImage to the application menu

Make the AppImage executable if needed, then install its launcher for your user:

```sh
chmod +x "$HOME/Downloads/My App.AppImage"
./desktop-file-generator "$HOME/Downloads/My App.AppImage" --install
```

The default display name is `My App`. The generator creates an initials icon unless you supply artwork; it does not extract the AppImage's embedded icon. Your system still needs to be able to run the AppImage directly.

### Use your own icon

```sh
./desktop-file-generator /opt/my-app/my-app \
  --name "My App" --icon ./artwork/my-app.png --output-dir ./launchers
```

The tool copies the artwork into the output directory as `my-app.png`. PNG, SVG, and XPM are supported.

### Launch a command-line program in a terminal

```sh
./desktop-file-generator /usr/bin/top --name "System Monitor (top)" --terminal --install
```

### Regenerate an existing launcher

```sh
./desktop-file-generator /path/to/my-app --name "My App" --output-dir ./launchers --force
```

Existing output files are protected unless you pass `--force`.

## Where installed files go

`--install` writes the launcher to `${XDG_DATA_HOME}/applications/` and the icon to `${XDG_DATA_HOME}/icons/desktop-file-generator/`. The default data directory is `~/.local/share`. Use either `--install` or `--output-dir` in a single command.

Launchers reference the executable and icon by absolute path. Regenerate the launcher if you move either file.

Run `./desktop-file-generator --help` for the full list of options.
