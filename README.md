# CSC 301 Project

## Environment setup

### Google Colab

1. Open a Python notebook in Google Colab and connect to a CPU runtime.
2. Upload `requirements.txt` to the runtime's Files pane.
3. Run this setup cell:

   ```python
   %pip install -r /content/requirements.txt
   ```

4. Verify the imports in a new cell:

   ```python
   import numpy as np
   import matplotlib.pyplot as plt
   ```

### Local Python environment

Install Python 3.11 and open a terminal in the folder containing `requirements.txt`.

#### Windows PowerShell

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -c "import numpy, matplotlib.pyplot"
```

#### macOS, Linux, or WSL

```bash
python3.11 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -c "import numpy, matplotlib.pyplot"
```

The import check exits silently when setup succeeds. To work in a local notebook, install JupyterLab into the same environment and start it from the project folder.

| Platform | Install JupyterLab | Start JupyterLab |
|---|---|---|
| Windows PowerShell | `.\.venv\Scripts\python.exe -m pip install jupyterlab` | `.\.venv\Scripts\jupyter-lab.exe` |
| macOS, Linux, or WSL | `.venv/bin/python -m pip install jupyterlab` | `.venv/bin/jupyter-lab` |
