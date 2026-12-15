# Secretcheck

![Python](https://img.shields.io/badge/Python-3.15%2B-555555) ![Type](https://img.shields.io/badge/Type-CLI-555555)

A lightweight local source-code checker for potential accidentally exposed secret-like patterns. Developed by [wqzx0](https://github.com/wqzx0).

## Features

- Pattern-based inspection of local files and directories
- Reports file paths and character positions without matched values
- File SHA-256 fingerprints and inspection utilities

## Quick start

Recommended interpreter: Python 3.15.3 (`.python-version`).

Requires Python 3.15+; standard library only.

```bash
git clone https://github.com/wqzx0/secretcheck.git
cd secretcheck
```

## Usage

```bash
python main.py --mode secrets --dir .
python main.py --mode secrets --file main.py
python main.py --help
```

## Limitations and responsible use

Only inspect files you own or have permission to review. Results are informational. Detection is heuristic and can miss secrets or report false positives. Finding paths may be sensitive; rotate any genuine exposed credential.

[MIT License](LICENSE)
