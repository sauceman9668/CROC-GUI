# CROC-GUI
A graphical user interface for file transfering with croc 

This is a app I vibe coded with OpenCode I want to be completely clear 
# Croc GUI

A simple cross-platform graphical frontend for [croc](https://github.com/schollz/croc), built with Go and [Fyne](https://fyne.io/).

## Features
- Send files/folders or text with croc
- Receive using a croc code
- Optional custom code for sends
- Destination folder picker for receives
- Live transfer log and speed graph (show/hide + resize)
- Configurable croc executable path (works even if croc is not in PATH)
- Exposes common croc options (relay/pass/local/overwrite/hash/curve/etc.)
- Extra arguments field for advanced croc CLI flags

## Requirements
- [croc](https://github.com/schollz/croc) installed (or provide a path to the croc executable in the app)
- No croc binary is bundled with this app

## Download / Run
- Download a release build for your OS/architecture (if provided)
- Linux: make executable and run
  - `chmod +x ./croc-gui && ./croc-gui`
- Windows: run `croc-gui.exe`
- macOS: run the macOS build for your architecture (If someone with either a Mac SDK or a Mac can compile this I would be thankful) 

If croc is not in your PATH, open **Options → Environment** and set the **Croc executable path**.

## Build from source
### Prerequisites 
- Go 1.22+
- Fyne dependencies for your platform: https://docs.fyne.io/started/

### Build
```bash
go mod tidy
go build -o croc-gui .
