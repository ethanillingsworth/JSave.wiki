# Command Utility

To get started with the JSave command utility you'll need to install jsave from pip
```
pip install jsave
```

Utilize any of the commands within a module as such. You can find all modules [here](#modules)
```
python -m jsave.cmd.MODULE_NAME.COMMAND_NAME
```

Example:
```
python -m jsave.cmd.pickle.read test.dat
```

Output:
```
This is a test message read from a pickled file!
```

## Modules

### json

#### save
```
python -m jsave.cmd.json.save
```

```
usage: save.py [-h] [-c CLONE] [-i INPUT] [--indent INDENT] file

save data to a file

positional arguments:
  file                  filename to save the data to -- if no args are specified the file will be created with no data

options:
  -h, --help            show this help message and exit
  -c CLONE, --clone CLONE
                        clone data from another file to the output file
  -i INPUT, --input INPUT
                        data to save to file, dict or list
  --indent INDENT       indent to format the file with
```

#### read
```
python -m jsave.cmd.json.read
```

```
usage: read.py [-h] [-k KEY] [--indent INDENT] [--safe-mode | --no-safe-mode] file

read data from a file

positional arguments:
  file                  filename read the data from

optional arguments:
  -h, --help            show this help message and exit
  -k KEY, --key KEY     add key to read from the file
  --indent INDENT       indent to format the data with, use -1 for no formatting
  --safe-mode, --no-safe-mode
                        toggle safe mode on or off
```

#### update
```
python -m jsave.cmd.json.update
```

```
usage: update.py [-h] file key value

update data in a file

positional arguments:
  file        file to update
  key         key path to update
  value       value to put at key path

options:
  -h, --help  show this help message and exit
```

### pickle

#### read
```
python -m jsave.cmd.pickle.read
```

```
usage: read.py [-h] file

read data from a file

positional arguments:
  file        filename read the data from

optional arguments:
  -h, --help  show this help message and exit
```

#### save
```
python -m jsave.cmd.pickle.save
```

```
usage: save.py [-h] file data

pickle data into a file

positional arguments:
  file        filename save the data to
  data        data to write to file

optional arguments:
  -h, --help  show this help message and exit
```