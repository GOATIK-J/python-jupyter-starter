# Python + Jupyter Starter

A beginner-friendly workspace for Python practice and data exploration.

## 1. Install the tools (Windows)

Install Python and Git from their official websites, or use Windows Package Manager:

```powershell
winget install -e --id Python.Python.3.13
winget install -e --id Git.Git
```

Close and reopen PowerShell, then verify:

```powershell
python --version
git --version
```

## 2. Clone this repository

```powershell
git clone https://github.com/GOATIK-J/python-jupyter-starter.git
cd python-jupyter-starter
```

## 3. Create an environment and install dependencies

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

If PowerShell blocks activation, run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` once, then activate again.

## 4. Launch JupyterLab

```powershell
jupyter lab
```

Open `notebooks/01-python-starter.ipynb` from the JupyterLab file browser and run the cells from top to bottom.

## 5. Save your work with Git

```powershell
git add .
git commit -m "Add my first notebook experiments"
git push
```

## Project structure

```text
python-jupyter-starter/
├── notebooks/
│   └── 01-python-starter.ipynb
├── .gitignore
├── requirements.txt
└── README.md
```

The notebook uses a tiny illustrative dataset; replace it with your own data as you learn.
