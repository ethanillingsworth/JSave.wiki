The JFile class is what it sounds like, providing all the neccessary methods to manipulate the specified filepath.

Args:

`filepath (string)`

## Save
Saves a python dict to filepath as JSON data

Args:

`data (dict)`

`indent (int) = 4`

Returns:

`JData that was written to file`

```py
from jsave import JFile

data = {
    "This is some dict in python": "It is very cool"
}

file = JFile("save.json")

# save data as JSON to file save.json
file.save(data, 4)
```

## Read
Reads a JSON file.

Args:

`keys (StringList) = []`

`safe_mode (bool) = True`

Returns:

`JSONData from file`

```py
from jsave import JFile

file = JFile("save.json")

print(file.read())
# {"This is some sample data": "Indeed it is"}
```

If you only want to grab specific keys you can specify them with the `keys - [str]` parameter.

```py
from jsave import JFile

file = JFile("save.json")

print(file.read(keys=["Hello"]))
# {"Hello": "World"}
```

If one of the keys you're searching for dosent exist then you'll get an error like this.
```
Exception: 'World' could not be loaded, please make sure it is in 'save.json'
(or set parameter 'safe_mode' to False)
```

If you would like to skip over keys the read function cant find, set `safe_mode - bool` to `False`.

```py
from jsave import JFile

file = JFile("save.json")

print(file.read(keys=["Hello", "Guy"], safe_mode=False))
# Cannot find key Guy, but safe_mode is False so it skips over it.
# {"Hello": "World"}
```

## Delete
Delete a file at the specified filepath.

```py
from jsave import JFile

file = JFile("save.json")

file.delete()
# file is deleted
```

## Update

Update value at key for specified filepath.

Args:

`key (str)`

`value (object)`

```py
from jsave import JFile

file = JFile("save.json")

file.update("Hello/World", 10)

print(file.read())
# {"will not overwrite": true, "Hello":{"World": 10}}

```

