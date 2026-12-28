# Python practice

This is where I'm keeping my Python and Jupyter practice as I get started. I'll add notebooks here as I work through examples and try things out.

## Setup (Windows)

First, install Python and Git if they aren't already on your computer.

You can install them with Windows Package Manager:

```powershell
winget install -e --id Python.Python.3.13
winget install -e --id Git.Git
```

Close and reopen PowerShell, then check that both commands work:

```powershell
python --version
git --version
```

## Get the project

```powershell
git clone https://github.com/GOATIK-J/python-jupyter-starter.git
cd python-jupyter-starter
```

Create a virtual environment and install the packages:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

If PowerShell doesn't allow the activation command, you may need to run this once:

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

## Open the notebook

Run:

```powershell
jupyter lab
```

In the browser tab that opens, go to `notebooks/01-python-starter.ipynb`. Run the cells one by one.

## Files

- `notebooks/` — Jupyter notebooks
- `requirements.txt` — packages used in the notebooks
- `.gitignore` — files that shouldn't be committed

## Saving changes

After making changes to a notebook:

```powershell
git add .
git commit -m "Update Python practice notebook"
git push
```

The data in the first notebook is made up for practice. It isn't a real dataset.
