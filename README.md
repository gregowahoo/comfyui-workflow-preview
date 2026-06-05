# ComfyUI Workflow Preview

A Windows Explorer thumbnail / preview handler for ComfyUI workflow `.json` files. See what a workflow looks like before you open it — right in Explorer's preview pane.

## Components

- **`install.py`** — installer/uninstaller (run as Administrator). Registers the preview handler with Windows.
- **`preview_handler.py`** — the COM preview handler invoked by Explorer.
- **`renderer.py`** — renders a workflow JSON into an image (PIL).
- **`viewer.py`** — standalone viewer for opening a workflow and seeing the rendered preview without Explorer.

## Requirements

- Windows
- Python 3.10+
- `pip install -r requirements.txt` (Pillow, pywin32)

## Install

```bash
# Run as Administrator
python install.py
```

## Uninstall

```bash
# Run as Administrator
python install.py uninstall
```
