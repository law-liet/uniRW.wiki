## Line
A Line object describes the delimiter and assigns name to each columns of each lines in a data file.

```python
line = Line('<delimiter/regular expression>', {<name>: <column number>})
#  Attributes
line.delimiter  # '<delimiter/regular expression>'
line.name_col_dict  # {<name>: <column number>}
```

For example, (users should try splitting line by the delimiter or regex before defining the line object.)

```Python
# Name,Subject,Grade,Rank
# Alice,Math,4.0,1
comma_line = Line(',', {'Name': 0, 'Subject': 1, 'Grade': 2, 'Rank': 3})
# Name    Subject   Grade  Rank
# Alice    Math   4.0  1
spaces_line = Line('\s+', {'Name': 0, 'Subject': 1, 'Grade': 2, 'Rank': 3})
```

Set header from a raw data line:

```Python
comma_line = Line(',')
comma_line.store('Name,Subject,Grade,Rank')  # store a raw data line
comma_line.set_header()
# the above is the same as: 
#    comma_line = Line(',', {'Name': 0, 'Subject': 1, 'Grade': 2, 'Rank': 3})
```

Dictionary-like access of current stored line:

```Python
comma_line.store("Alice,Math,4.0,1")  # store a raw data line
# access by name
comma_line['Name']  # 'Alice'
comma_line['Rank']  # '1'
# access by index
comma_line[1]  # 'Math'
comma_line[2]  # '4.0'
```

Clear header and line stored:

```
comma_line.clear()
```

## DataFile
A DataFile object describes the file name, the line object, and the line number of header (if any) of a data file that a [reader](https://github.com/law-liet/uniRW/wiki/HReader) reads

```python
data_file = DataFile('<file name/path>', <Line object>, <header lineno (starting from 0)>)
# Attributes
data_file.file_name  # '<file name/path>'
data_file.line  # <Line object>
data_file.header_lineno  # <header lineno> with default -1
```

Specifying the header line number allows the [reader](https://github.com/law-liet/uniRW/wiki/HReader) automatically set up `name_col_dict` for the line object.

```python
# data/example1.csv:
#     Name,Subject,Grade,Rank
#     Alice,Math,4.0,1
example_file1 = DataFile('data/example1.csv', Line(','), 0)
# data/example2.csv:
#     xxxx (some descriptions)
#     Name  Subject Grade  Rank
#     Alice  Math 4.0  1
example_file2 = DataFile('data/example2.csv', Line('\s+'), 1)
```
