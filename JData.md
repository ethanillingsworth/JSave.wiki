JData contains a variety of methods to use on JSON Data

Args:

`data: str or list or dict`

```py
from jsave import JData, JFile

# From string
stringdata = '{"Im some": "Json Data"}'
jdata = JData(stringdata)

# From read
file = JFile("save.json")
jdata = file.read()

# From dict
somedata = {
    "Hello": "World"
}

jdata = JData(somedata)
```

## prettify
Returns JData with formating

Args:

`indent: int = 4`

Returns:

`JData as str with formmating`

```py
from jsave import JData

# From dict
somedata = {"Hello": "World"}

jdata = JData(somedata)

print(jdata.prettify())
#Output:
#{
#    "Hello": "World"
#}

print(jdata.prettify(indent=2))
#Output:
#{
#  "Hello": "World"
#} 
```

## set_value
The set_value method works in a similar way to setting keys for dicts with some added comfort featues

Args:

`key: str or int`

`value: object`

Returns:

`Previous JData modified`

Set a single value
```py
from jsave import JData

# From dict
somedata = {"Hello": "World"}

jdata = JData(somedata)

jdata.set_value("Hello", 10)

print(jdata)
# {"Hello": 10}
```


Set a nested value
```py
from jsave import JData

# From dict
somedata = {
    "Hello": {
        "World": 10
    }
}

jdata = JData(somedata)

jdata.set_value("Hello/World", 467)

print(jdata)
# {"Hello": {"World": 467}}
```

Set a value that dosent exist
```py
from jsave import JData

# From dict
somedata = {}

jdata = JData(somedata)

jdata.set_value("Hello/World", 467)

print(jdata)
# {"Hello": {"World": 467}}
```

## get_value
The get_value method works in a similar way to getting keys from a dict

Args:

`key: str`

Returns:

`Value at key`

```py
from jsave import JData

# From dict
somedata = {
    "Hello": {
        "World": 10
    }
}

jdata = JData(somedata)

print(jdata.get_value("Hello/World"))
# 10
```

## keys
Returns:

`Keys from data`

Example
```py
from jsave import JData

# From dict
somedata = {
    "Hello": {
        "World": 10
    },
    "World2": 22
}

for key in somedata.keys():
    print(key)

# Hello World2

```

## values
Returns:

`Values from data`

Example
```py
from jsave import JData

# From dict
somedata = {
    "Hello": {
        "World": 10
    },
    "World2": 22
}

for val in somedata.values():
    print(val)

# {"World": 10} 22

```