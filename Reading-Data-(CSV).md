## Ingredients

* [Python CSV Module](https://docs.python.org/2/library/csv.html)

## Steps

### 1) Have a valid CSV file around.

CSV files are usually composed of two parts: The header and the body. The header is usually the first line of the file.

Here's an example

```csv
first_name,last_name,age
Jesse,Panganiban,24
Omar,Lozada,28
```

CSV is also simple to use work with. It's just a bunch of lines with values separated by commas. True to its name, Comma Separated Values.

### 2) Get the file pointer.

The normal scripting way is by locating the file by its path:

```python
with open('users.csv', 'r') as csv_f:
    # csv_f is the file pointer.
```

In some cases where you are receiving this from an HTTP request, you can get it from here (like in flask):

```python
from flask import request

csv_f = request.files[<field name>]
```

### 3) Parse it!

Now that you have the file pointer, you can start reading it.

```python
import csv

# `csv.DictReader` assumes that the first line is the header.
reader = csv.DictReader(csv_f)

# reader is an iterable. Each item is a row.
for row in reader:
    # And each row is a normal python dictionary with each value assigned to its appropriate key.
    print row
    print row['first_name']
    print row['last_name']
```

### 4) Next Steps

You can read about the following:
* [Persisting Data (SQLAlchemy)](https://github.com/infoshift/guides/wiki/Persisting-Data-(SQLAlchemy))