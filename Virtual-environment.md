#### Virtual environment without conda

A virtual environment without conda can be created using python:
```bash
python -m venv /path/to/new/virtual/environment
. /path/to/new/virtual/environment/bin/activate
```
The proceeding is then identical to what has been specified so far and the python path to the virtual environment must be added to the current python path:
```bash
export PYTHONPATH=~/.local/lib/python3.7/site-packages:$PYTHONPATH
```