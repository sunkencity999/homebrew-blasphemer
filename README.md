# Blasphemer Homebrew Tap

Homebrew tap for [Blasphemer](https://github.com/sunkencity999/blasphemer) - Enhanced LLM decensoring tool optimized for macOS (Apple Silicon).

## Installation

```bash
brew tap sunkencity999/blasphemer
brew install blasphemer
```

## Usage

```bash
# Interactive launcher
blasphemer.sh

# Command line
blasphemer Qwen/Qwen2.5-3B-Instruct

# Convert to GGUF
convert-to-gguf.sh ~/blasphemer-models/my-model
```

## Features

- **Apple Silicon Support**: Native MPS GPU acceleration
- **Checkpoint System**: Automatic resume after interruptions
- **LM Studio Integration**: One-command GGUF conversion
- **Interactive Interface**: Menu-driven launcher
- **Tested & Stable**: 34 passing tests

## Documentation

- [Main Project](https://github.com/sunkencity999/blasphemer)
- [User Guide](https://github.com/sunkencity999/blasphemer/blob/master/USER_GUIDE.md)
- [Homebrew Guide](https://github.com/sunkencity999/blasphemer/blob/master/HOMEBREW.md)
- [Testing Guide](https://github.com/sunkencity999/blasphemer/blob/master/TESTING.md)

## Updating

```bash
brew update
brew upgrade blasphemer
```

## Uninstalling

```bash
brew uninstall blasphemer
brew untap sunkencity999/blasphemer
```

## Issues

Report issues at: [Blasphemer Issues](https://github.com/sunkencity999/blasphemer/issues)

## About

Blasphemer removes censorship from transformer-based language models without expensive post-training. It's an enhanced fork of [Heretic](https://github.com/p-e-w/heretic) with macOS optimizations.

Developed by Christopher Bradford ([@sunkencity999](https://github.com/sunkencity999))
