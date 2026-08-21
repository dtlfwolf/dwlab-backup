# dwlabbackup

`dwlabbackup` provides DW-Lab backup client classes and helpers.
It is intended to be built and deployed as a standard pip package.

## Build

Build standard Python distribution artifacts:

```bash
python3 -m build --no-isolation
```

## Install

Install into the active Python environment:

```bash
python3 -m pip install .
```

Install into a deployment target directory:

```bash
python3 -m pip install --target /opt/dwlab/python .
```
