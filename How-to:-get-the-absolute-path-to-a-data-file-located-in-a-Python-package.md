## For files located in a Python package

- The parent directory **must** be a Python package, i.e. contain a (possibly empty) file named `__init__.py`

```py
try:
    # Pyton 3.8+
    from importlib import resources
except ImportError:
    # Python 3.7
    import importlib_resources as resources


def main():
    ...
    with resources.path("dispatches.models.fossil_case.ultra_supercritical_plant.storage", "initialized_integrated_storage_usc.json") as p:
        path_to_file = Path(p).resolve()
    assert path_to_file.is_file()
    use_data(path_to_file)  # use str(path_to_file) if a string object is required
    ...
```

## For files outside of a Python package (TODO)

Use Pyomo's [`this_file_dir()`](https://pyomo.readthedocs.io/en/stable/library_reference/common/fileutils.html#pyomo.common.fileutils.this_file_dir) instead.