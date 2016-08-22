## Line & DataFile
### Line
A line object describes the delimiter and assigns name to each columns.
```python
Line('<delimiter/regular expression>', {<name>: <column number>})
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
# the above is the same as: comma_line = Line(',', {'Name': 0, 'Subject': 1, 'Grade': 2, 'Rank': 3})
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
### DataFile
A data file object describes the file name, the line structures, and the line number of header (if any).
```python
DataFile('<file name/path>', <Line>, <header lineno>) 
```
## OutputLine & OutputFile