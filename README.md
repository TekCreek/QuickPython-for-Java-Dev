# Python Tutorial

A set of Jupyter notebooks covering Python from basic operators to pandas. The environment is managed with [uv](https://docs.astral.sh/uv/).

## Setup

### 1. Install uv

Skip this if `uv --version` already works.

```bash
# Linux / macOS
curl -LsSf https://astral.sh/uv/install.sh | sh
```

```powershell
# Windows
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

Restart the terminal afterwards so `uv` is on your `PATH`.

### 2. Create the project

These commands create the project from scratch:

```bash
uv init --package --python 3.12 python-tutorial   # create the project
cd python-tutorial
uv add --dev ipykernel                            # kernel that runs the notebooks
uv add numpy pandas                               # used by notebooks 11 and 12
```

uv creates `pyproject.toml`, `uv.lock` and a `.venv` folder, and downloads Python 3.12 if it is missing. Put the notebooks in the `python-tutorial` folder.

**Already have this folder with its `pyproject.toml`?** Skip `uv init`, which fails on an existing project. Run `uv sync` inside the folder, then `uv add numpy pandas` if they are not yet listed under `dependencies`.

## Open the notebooks

### Option A: VS Code

1. Install the **Python** and **Jupyter** extensions.
2. Open the `python-tutorial` folder in VS Code.
3. Open a notebook, such as `1-operators.ipynb`.
4. Click **Select Kernel** (top right), then **Python Environments**, and choose `.venv`.
5. Run a cell with `Shift+Enter`.

### Option B: JupyterLab in the browser

```bash
uv run --with jupyter jupyter lab
```

JupyterLab opens in your browser, usually at <http://localhost:8888>. Open a notebook and keep the default **Python 3** kernel. Press `Ctrl+C` in the terminal to stop the server.

`--with jupyter` makes Jupyter available for this command without adding it to the project's dependencies.

## Notebooks

| # | Notebook |
|---|----------|
| 1 | [Operators](1-operators.ipynb) |
| 2 | [Variables and types](2-variables-and-types.ipynb) |
| 3 | [Strings](3-strings.ipynb) |
| 4 | [Control flow](4-control-flow.ipynb) |
| 5 | [Lists and tuples](5-lists-and-tuples.ipynb) |
| 6 | [Dicts and sets](6-dicts-and-sets.ipynb) |
| 7 | [Functions](7-functions.ipynb) |
| 8 | [Classes](8-classes.ipynb) |
| 9 | [Decorators and generators](9-decorators-and-generators.ipynb) |
| 10 | [Errors, files and imports](10-errors-files-imports.ipynb) |
| 11 | [NumPy arrays](11-numpy-arrays.ipynb) |
| 12 | [pandas DataFrames](12-pandas-dataframes.ipynb) |

## Adding packages

Use `uv add <package>` from a terminal in this folder, then restart the notebook kernel. Avoid `!pip install` in a cell: it bypasses `pyproject.toml` and `uv.lock`, and may install outside `.venv`.

## Troubleshooting

- **`ModuleNotFoundError`**: check that the notebook is using the `.venv` kernel, then run `uv sync`. For `numpy` or `pandas`, run `uv add numpy pandas`.
- **`.venv` is not in the VS Code kernel list**: run `uv sync`, then **Developer: Reload Window** from the Command Palette. Make sure you opened the `python-tutorial` folder itself.
- **Broken environment**: delete the `.venv` folder and run `uv sync` again.
