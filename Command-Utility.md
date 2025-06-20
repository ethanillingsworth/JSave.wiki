# Command Utility

To get started with the JSave command utility you'll need to install jsave from pip
```
pip install jsave
```

Then you can use any of the following modules by replacing the * with the name of module. You can find all modules [here](#modules)
```
python -m jsave.cmd.*
```

## Modules

### save
```
python -m jsave.cmd.save
```

```usage: save.py [-h] [-c CLONE] [-i INPUT] [--indent INDENT] file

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

### read
```
python -m jsave.cmd.read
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
blank@debian:~/Documents/python/JSave$ python -m jsave.cmd.read -h
usage: read.py [-h] [--indent INDENT] file

read data from a file

positional arguments:
  file             filename read the data from

options:
  -h, --help       show this help message and exit
  --indent INDENT  indent to format the data with, use -1 for no formatting
```

### update
```
python -m jsave.cmd.update
```

```
usage: read.py [-h] [--indent INDENT] file

read data from a file

positional arguments:
  file             filename read the data from

options:
  -h, --help       show this help message and exit
  --indent INDENT  indent to format the data with, use -1 for no formatting
blank@debian:~/Documents/python/JSave$ python -m jsave.cmd.update -h
usage: update.py [-h] file key value

update data in a file

positional arguments:
  file        file to update
  key         key path to update
  value       value to put at key path

options:
  -h, --help  show this help message and exit
```