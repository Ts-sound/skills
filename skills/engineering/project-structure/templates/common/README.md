# ${PROJECT_NAME}

Brief description of the project.

**Language**: [English](README.md) | [中文](README.zh.md)

## Features

- Feature 1
- Feature 2

## Installation

### Option 1: Virtual Environment (Recommended)

```powershell
# Windows
.\scripts\setup-venv.ps1
.\.venv\Scripts\Activate.ps1
```

```bash
# Unix
./scripts/setup.sh
source venv/bin/activate
```

### Option 2: Global Install

```bash
pip install -r requirements.txt
```

## Usage

```bash
python main.py
```

## Testing

```bash
pytest tests/ -v
pytest tests/ --cov=src --cov-report=html
```

## Building

```powershell
# Windows
pyinstaller -F -w -n "${PROJECT_NAME}" main.py
```

```bash
# Unix
./scripts/build.sh
```

## Documentation

See [docs/](docs/) for detailed documentation.

## License

MIT License - See [LICENSE](LICENSE)