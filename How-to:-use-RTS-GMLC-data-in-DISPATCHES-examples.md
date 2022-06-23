A subset of the RTS-GMLC data (specifically, the CSV files in https://github.com/GridMod/RTS-GMLC/tree/master/RTS_Data/SourceData) are available through the [dispatches-sample-data](https://pypi.org/dispatches-sample-data) Python package or at [gmlc-dispatches/sample-data](https://github.com/gmlc-dispatches/sample-data) on GitHub.

## Importing and using the package in Python code

```py
from dispatches_sample_data import rts_gmlc

print(rts_gmlc.path)  # .path is a pathlib.Path object with the absolute path to the directory containing the data

for csv_path in sorted(rts_gmlc.path.rglob("*.csv")):
    print(csv_path)
```

## Installing the package

- If the package is not already specified in `requirements-dev.txt`, it can be installed manually:

```sh
pip install dispatches-sample-data
pip install "dispatches-sample-data @ https://github.com/gmlc-dispatches/sample-data"
```