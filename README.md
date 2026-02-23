# warmth

Control macOS Night Shift from the command line.

## Install

```bash
cp warmth ~/bin/warmth
chmod +x ~/bin/warmth
```

Make sure `~/bin` is in your `PATH`:

```bash
echo 'export PATH="$HOME/bin:$PATH"' >> ~/.zshrc
```

## Usage

```
warmth          # show current status
warmth on       # max warmth (100%)
warmth off      # turn off Night Shift
warmth 0.7      # set to 70%
warmth --help   # show usage
```

## How it works

Uses Apple's private `CoreBrightness` framework (`CBBlueLightClient`) — the same API that System Settings uses to control Night Shift. The script invokes Swift via Python to call the Objective-C runtime directly.

## Requirements

- macOS (tested on macOS 15)
- Python 3 (ships with macOS)
- Swift (ships with Xcode Command Line Tools)
