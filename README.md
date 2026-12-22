# vim-msi

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

A WiX project that packages Vim as a Windows Installer (MSI) package.

## Releases

This repository checks [vim-win32-installer](https://github.com/vim/vim-win32-installer) daily for new releases and builds an MSI when a new release becomes available.
Only the 10 most recent releases are retained.

## Install location

By default, the MSI installs Vim in `X:\Program Files\vim\` and creates a version-specific runtime subdirectory named `vimXY` (e.g., `vim92`).

When installing the MSI without the UI, use the `INSTALLDIR` property to specify an alternative parent directory.

## Feature names

For silent installations, use the `ADDLOCAL` property to specify a comma-separated list of features to install.
Feature names are case-sensitive.

| Feature | Installed by default | Description |
|----------------------|:--------------------:|------------------------------------------------|
| `Vim` | Yes | Installs the Vim and gVim binaries (required). |
| `ShellIntegration` | Yes | Adds Vim to the File Explorer context menu. |
| `DesktopShortcuts` | No | Creates desktop shortcuts. |
| `StartMenuShortcuts` | Yes | Creates Start menu shortcuts. |
| `DefaultVimrc` | Yes | Installs the default Vim configuration file. |

## Default vimrc settings

For silent installations, use the following MSI properties to customize the configuration provided by the `DefaultVimrc` feature.

| MSI Property     | Range                                                | Default    | Description                               |
|------------------|------------------------------------------------------|------------|-------------------------------------------|
| `VIMRC_BEHAVIOR` | `compatible`, `nocompatible`, `defaults`, `enhanced` | `enhanced` | Compatibility and enhancements            |
| `VIMRC_MAPPINGS` | `default`, `windows`                                 | `windows`  | Remap some ctrl keys for Windows behavior |
| `VIMRC_MOUSE`    | `default`, `xterm`, `windows`                        | `windows`  | Right and left mouse button behavior      |

The `VIMRC_BEHAVIOR` property supports the following values.

- `compatible` enables Vi compatibility.
- `nocompatible` uses Vim's default settings without enhancements.
- `defaults` enables additional enhancements by sourcing `defaults.vim`.
- `enhanced` enables all enhancements by sourcing `vimrc_example.vim`.
