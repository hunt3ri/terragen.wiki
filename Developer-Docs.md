## Dev Dependencies
To hack on the project pip install the dev dependencies:
```
pip install -r requirements_dev.txt
```

## Linting / Formatting

Linting: `flake8`

Formatting: `black .`

## Building Project
A new release created as follows:
```
bumpversion --current-version 0.1.0 minor setup.py providers/__init__.py
python -m build
twine upload --repository-url https://test.pypi.org/legacy/ dist/*
```
