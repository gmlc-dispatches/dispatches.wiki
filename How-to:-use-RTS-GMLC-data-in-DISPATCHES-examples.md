A subset of the RTS-GMLC data (specifically, the CSV files in the `SourceData` and `timeseries_data_files` from https://github.com/GridMod/RTS-GMLC/tree/master/RTS_Data) are available through the [dispatches-sample-data](https://pypi.org/dispatches-sample-data) Python package or at [gmlc-dispatches/sample-data](https://github.com/gmlc-dispatches/sample-data) on GitHub.

## Importing and using the package in Python code

```py
from dispatches_sample_data import rts_gmlc

print(rts_gmlc.path)              # .path is a pathlib.Path object with the absolute path to the directory containing the data
print(rts_gmlc.source_data_path)  # .source_data_path points to rst_gmlc.path / "SourceData" and is the path that should be passed to Prescient

# use str(rts_gmlc.source_data_path) if the function that will receive the path as an argument does not support `pathlib.Path` objects

for csv_path in sorted(rts_gmlc.path.rglob("*.csv")):
    print(csv_path)
```

## Installing the package

- If the package is not already specified in `requirements-dev.txt`, it can be installed manually:

```sh
pip install dispatches-sample-data==22.06.23.4
pip install "dispatches-sample-data @ https://github.com/gmlc-dispatches/sample-data"
```