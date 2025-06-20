The JFile class is what it sounds like, providing all the neccessary methods to manipulate the specified filepath.

Args:

`filepath (string)`

## create
Creates a blank file

```py
from jsave import JFile

file = JFile("test.json")

file.create()

print(file.read())
# {}

```

## save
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

# Save data as JSON to file save.json
file.save(data, 4)
```

## read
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


## read_bytes

Read data from file as bytes

Returns:
    
`bytes from file`

Example
```py
from jsave import JFile

file = JFile("sample.json")

b = file.read_bytes()

# Print out the bytes from sample.json instead of a string
print(b)
```

## save_bytes
Write data to file as bytes

Args:
`data (bytes)`

```py
from jsave import JFile

file = JFile("sample.json")

# Example dictionary
data = {
    "name": "Alice",
    "age": 30,
    "city": "New York",
    "hobbies": ["reading", "cycling", "hiking"]
}
ww
# Convert dictionary to JSON string and then to bytes
json_bytes = json.dumps(data).encode("utf-8")

# Save bytes
file.save_bytes(json_bytes)
```
        
## delete
Delete a file at the specified filepath.

```py
from jsave import JFile

file = JFile("save.json")

file.delete()
# file is deleted
```

## update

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

## encyrpt

Encyrpt the current file

```py
from jsave import JFile

file = JFile("example.json")

# This will generate a .key file which will be used to decrpyt if needed
file.encrpyt()
```

## decyrpt

Decyrpt the current file

Returns:

`JData decrpyted from file`

```py
from jsave import JFile

# Encrypted file
f = JFile("save.json")

# Data from file
print(f.decrypt())

# Data also gets saved to the file so it can be retrived with .read
print(f.read())

```

## combine 
Combine JSON files into 1 file.

Args:

`files (JFileList)`

Lets begin with 2 sample json files

1.json
```json
{
  "user": {
    "id": 1,
    "name": "Alice",
    "email": "alice@example.com",
    "age": 28,
    "preferences": {
      "theme": "dark",
      "notifications": true
    }
  }
}

```

2.json
```json
{
  "order": {
    "orderId": 101,
    "userId": 1,
    "items": [
      {
        "productId": 501,
        "name": "Laptop",
        "quantity": 1,
        "price": 1200.99
      },
      {
        "productId": 502,
        "name": "Mouse",
        "quantity": 2,
        "price": 25.50
      }
    ],
    "total": 1251.99
  }
}
```


```py
from jsave import JFile

# File will be created if it dosent exist
combined_file = JFile("combine.json")


combined_file.combine([JFile("1.json"), JFile("2.json")])
```

combine.json
```json
{
  "user": {
    "id": 1,
    "name": "Alice",
    "email": "alice@example.com",
    "age": 28,
    "preferences": {
      "theme": "dark",
      "notifications": true
    }
  },
  "order": {
    "orderId": 101,
    "userId": 1,
    "items": [
      {
        "productId": 501,
        "name": "Laptop",
        "quantity": 1,
        "price": 1200.99
      },
      {
        "productId": 502,
        "name": "Mouse",
        "quantity": 2,
        "price": 25.50
      }
    ],
    "total": 1251.99
  }
}
```

## combine_paths
Combine JSON paths into 1 file.

Args:

`paths (StringList)`

This works very exactly like [combine](#combine), check that out to see 1.json, 2.json and combine.json contents.
```py
from jsave import JFile

# File will be created if it dosent exist
combined_file = JFile("combine.json")

combined_file.combine_paths(["1.json", "2.json"])
```