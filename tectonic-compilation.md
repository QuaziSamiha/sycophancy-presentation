# Compiling the Presentation with Tectonic

These steps build `main.tex` (Beamer, `buetacademic` theme) into `main.pdf` using
[Tectonic](https://tectonic-typesetting.github.io/), a self-contained LaTeX engine that
downloads the packages it needs.

## 1. Install Tectonic (one time, Windows)

Tectonic is **not** available through `winget`. Install it from the official GitHub release.
In PowerShell:

```powershell
$dir = "$env:USERPROFILE\tools\tectonic"
New-Item -ItemType Directory -Force $dir | Out-Null
Invoke-WebRequest "https://github.com/tectonic-typesetting/tectonic/releases/download/tectonic%400.17.0/tectonic-0.17.0-x86_64-pc-windows-msvc.zip" -OutFile "$dir\tectonic.zip"
Expand-Archive "$dir\tectonic.zip" -DestinationPath $dir -Force
Remove-Item "$dir\tectonic.zip"
& "$dir\tectonic.exe" --version     # should print: Tectonic 0.17.0
```

On this machine it is already installed at:

```
C:\Users\user\tools\tectonic\tectonic.exe
```

### Optional: add Tectonic to PATH

This lets you type `tectonic` from any terminal:

```powershell
[Environment]::SetEnvironmentVariable("Path", $env:Path + ";$env:USERPROFILE\tools\tectonic", "User")
```

Close and reopen the terminal (and VS Code) afterwards.

## 2. Compile the slides

Open a terminal in the project folder (`sycophancy-presentation`) and run:

```powershell
# if Tectonic is on PATH
tectonic main.tex

# otherwise, use the full path
& "$env:USERPROFILE\tools\tectonic\tectonic.exe" main.tex
```

This writes **`main.pdf`** in the same folder. Tectonic reruns TeX automatically when needed,
so a single command gives the final PDF.

- **First run:** takes a few minutes and needs internet, because Tectonic downloads the LaTeX
  packages and fonts. They are cached in `%LOCALAPPDATA%\TectonicProject\Tectonic`.
- **Later runs:** fast, and they work offline as long as no new packages are added.

## 3. See the updated document

1. Edit `main.tex` (or the theme file / images in `figures/`).
2. Save, then rerun `tectonic main.tex`.
3. Open `main.pdf`:
   - **In VS Code:** open `main.pdf` in a tab. Most PDF viewer extensions reload automatically
     after each rebuild.
   - **Outside VS Code:** use a viewer that reloads automatically, such as SumatraPDF.

> Adobe Acrobat locks the PDF while it is open, so Tectonic can't overwrite it.
> Close the file in Acrobat before rebuilding, or use another viewer.

## 4. Useful options

| Command | What it does |
|---|---|
| `tectonic main.tex` | Normal build, produces `main.pdf` |
| `tectonic --keep-logs main.tex` | Also keeps `main.log`, which helps with debugging warnings and errors |
| `tectonic --print main.tex` | Prints the full TeX output to the terminal |
| `tectonic --keep-intermediates main.tex` | Keeps `.aux`, `.nav`, `.toc` and other intermediate files |
| `tectonic -o build main.tex` | Writes the output into a `build` folder (create the folder first) |

## 5. Warnings and errors

- **`Overfull \hbox` / `Overfull \vbox`** warnings mean some text slightly overflows a slide.
  The PDF is still produced. To fix one, shorten the text, or reduce a figure's `height=` or the
  bullet spacing (`\itemsep`) on the slide at the line number shown.
- **`Fontconfig error: Cannot load default config file`** is harmless on Windows and can be
  ignored.
- If the build **fails**, rerun with `--keep-logs` and look at the first error in `main.log`.
  Common causes are a missing image in `figures/` or a typo in a LaTeX command.

## Alternative: MiKTeX

MiKTeX is also installed, so the slides can be built without Tectonic:

```powershell
latexmk -pdf main.tex
```
