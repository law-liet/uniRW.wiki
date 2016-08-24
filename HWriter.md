Take a look at [General Idea](https://github.com/law-liet/uniRW/wiki/General-Idea), [Output](https://github.com/law-liet/uniRW/wiki/Output), [Value](https://github.com/law-liet/uniRW/wiki/Value), and [Hierarchy](https://github.com/law-liet/uniRW/wiki/Hierarchy) first.

A HWriter writes a dictionary to a new file according to the hierarchy specification.

```Python
writer = HWriter(<hierarchy spec>, value_line=[<value>])
writer.hierarchy_spec  # a hierarchy specification of the expected input dictionary.
writer.value_line  # a list of (state) values describing each line to be printed.
```

## Write
```Python
HWriter(<hierarchy spec>, [<value>]).write(
    out_file=<output file (OutputFile)>,
    value_hierarchy=<value hierarchy (dict)>,
    mode=<open file mode>,  # default 'w'
    sort_by='<sort by (str)>',  # the column name to be sorted by, default 'None'
    reverse=<sort in reverse order or not (bool)>,  # default False  
)
```

Writing procedure:

1.  flatten the dictionary according the hierarchy specification by calling `Hierarchy.flatten`.
2.  print the foreword in `out_file.foreword`.
3.  print the header in `out_file.header`. If `[]`, use the `name` of each value in `value_line` as the header.
4.  print the values line by line, joined by `out_file.line.delimiter/start_char/end_char`
5.  print the epilogue in `out_file.epilogue`.

There is also a method called `write_flat` which is the same as `write` except for replacing `value_hierarchy` with `value_hierarchy` flattened by `Hierarchy.flatten`.

```Python
# Example:
hierarchy_spec = {name: {subject: [grade, rank]}}
value_line = [name, subject, grade, rank]
example_dict = {'Alice': {'Math': {'Grade': 4.0, 'Rank': 1}, 'CS': {'Grade': 3.8, 'Rank': 2}},
              'Bob': {'Math': {'Grade': 3.5, 'Rank': 2}, 'CS': {'Grade': 4.0, 'Rank': 1}}
new_example_file = OutputFile('data/new_example.csv', OutputLine(','))
HWriter(hierarchy_spec, value_line).write(new_example_file, example_dict, sort_by='Grade')
# data/new_example.csv:
#    Name,Subject,Grade,Rank
#    Alice,Math,4.0,1
#    Bob,CS,4.0,1
#    Alice,CS,3.8,2
#    Bob,Math,3.5,2
```