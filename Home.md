Welcome to the tablespoon wiki!

# Deploy New Package

1. Update Version in `pyproject.toml`
2. Run `poetry update`
3. Build `poetry build`
4. Share `poetry poetry publish -u pypi_username -p pypi_pass`


The docs used is `mkdocs`. 

## Install needed packages

```
pip install mkdocs
pip install mkdocs-material # https://squidfunk.github.io/mkdocs-material/getting-started/
pip install mkdocstrings #https://mkdocstrings.github.io/#installation
pip install mkdocstrings[crystal,python]
```

## Test localhost

```
mkdocs serve
```

# Push

push new docs with 

```
mkdocs gh-deploy --force
```