Welcome to the EvalOpTools wiki!

# Setup (Linux)

Create a virtual environment.

```bash
python3 -m venv venv
```

Activate the virtual environment.

```bash
source venv/bin/activate
```

Install required packages.

```bash
python -m pip install -r requirements.txt
```

Install source code.

```bash
pip install -e .
```

# Test

```bash
python -m unittest discover -v
```