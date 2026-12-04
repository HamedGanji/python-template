# Scientific Python Template

[![Tests](https://github.com/HamedGanji/python-template/actions/workflows/test.yaml/badge.svg?branch=main)](https://github.com/HamedGanji/python-template/actions/workflows/test.yaml)
[![Python 3.12](https://img.shields.io/badge/python-3.12-blue)](https://www.python.org/)
[![uv](https://img.shields.io/badge/package%20manager-uv-blue)](https://docs.astral.sh/uv/)

A small, reproducible Python template for scientific calculations.

## Requirements

- Python 3.12
- [uv](https://docs.astral.sh/uv/)

## Install uv

### Windows PowerShell

```powershell
# Install uv
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"

# Restart the terminal, then verify the installation
uv --version
```

Alternatively, use Windows Package Manager:

```powershell
# Install uv with winget
winget install --id=astral-sh.uv -e
```

### Linux or macOS

```bash
# Install uv
curl -LsSf https://astral.sh/uv/install.sh | sh

# Restart the terminal, then verify the installation
uv --version
```

## Quick start

```powershell
# From the project directory, install the locked dependencies
uv sync --locked

## Activate the environment

Activation is optional because `uv run` automatically uses the project environment.

### Windows PowerShell

```powershell
# Activate the environment
.venv\Scripts\Activate.ps1
```

### Windows Command Prompt

```bat
:: Activate the environment
.venv\Scripts\activate.bat
```

### Linux or macOS

```bash
# Activate the environment
source .venv/bin/activate
```