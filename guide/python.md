# Python

## Python modules

We checked these versions on a Kitsune login node on December 7, 2026.

| Module | Python version | Packages and requirements |
| --- | --- | --- |
| `python-scientific/3.14` | 3.14.9 | NumPy, SciPy, pandas, Matplotlib, h5py, and JupyterLab |
| `python-ml/2026.11` | 3.12.15 | CPU stack with PyTorch, Hugging Face Transformers, scikit-learn, and JupyterLab. Lmod loads `gcc/16.2.0-wx3zimo` for you. |
| `miniforge/3` | 3.14.10 in the base environment | Conda and Mamba. Each project environment can specify its own Python version. |
| `python/3.14.9-nuxnjsk` or `python/3.15.2-h5yrybq` | 3.14.9 or 3.15.2 | Standalone Spack builds. Load `gcc/16.2.0-wx3zimo` first. |

Run `module --version` to check which module system your shell is using. If it reports Tcl Environment Modules and `LMOD_DIR` is set, switch to Lmod with `source "$LMOD_DIR/../init/bash"`. Then list the Python modules or read the help for a specific module.

```bash
module avail python miniforge
module spider python
module help python-scientific/3.14
```

Load one Python module at a time. Check the interpreter's version and path after loading it.

```bash
module load python-scientific/3.14
python --version
python -c 'import sys; print(sys.executable)'
```

Before switching modules, deactivate your project environment and unload the Python module you were using.

## Project environments

Create your environment in a project directory you can reach from both login and compute nodes.

### `venv` and `pip`

Use a standalone Python module to create a virtual environment. Run these commands from your project directory.

```bash
module load gcc/16.2.0-wx3zimo python/3.14.9-nuxnjsk
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Use the last command if your project has a `requirements.txt` file. For an individual package, run `python -m pip install PACKAGE` with its name. Both standalone Spack builds support `venv`, which installs `pip` in the environment.

In a new shell or Slurm job, load the same GCC and Python modules and activate the existing environment with `source .venv/bin/activate` from your project directory.

### Miniforge

Use Miniforge if your project needs Conda packages or a different Python version. The commands below create a `.conda` environment with Python 3.12 and NumPy in your project directory.

```bash
module load miniforge/3
eval "$(conda shell.bash hook)"
conda create --prefix ./.conda python=3.12 numpy
conda activate ./.conda
python --version
```

To add a package, run `conda install --prefix ./.conda PACKAGE` with its name. In a new shell or Slurm job, load `miniforge/3`, run the Bash hook, and activate `./.conda` from your project directory.
