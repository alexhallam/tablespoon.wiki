Welcome to the tablespoon wiki!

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