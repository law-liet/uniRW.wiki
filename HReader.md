Take a look at [General Idea](https://github.com/law-liet/uniRW/wiki/General-Idea), [Input](https://github.com/law-liet/uniRW/wiki/Input), [Value](https://github.com/law-liet/uniRW/wiki/Value), and [Hierarchy](https://github.com/law-liet/uniRW/wiki/Hierarchy) first.

A HReader reads through data files and generates a dictionary with respect the given hierarchy specification.

```Python
reader = HReader(<hierarchy spec>, state=<state (State)>, filter_f=<filter predictate>)
reader.hierarchy_spec  # hierarchy specification for storing the data
reader.state  # the evolving state with default State({})
reader.filter_f  # the predicate for filtering: State * Line -> bool, with default always returning true.
```

## Read One File
```Python
HReader(<hierarchy spec>, <state>, <filter_f>).read(
  data_file=<data file (DataFile)>, 
  mode=<open file mode>,  # default w
  apply_post_map=<apply post map or not (bool)>,  # default False
  carry_state=<mutate the input state or not>  # default False
)
```

The whole reading procedure:

1.  Open the data file.
2.  Read a line.
3.  Check `line number == header line number (data_file.header_lineno)`. If `True`, run `data_file.line.set_header()`.
4.  Update the state by calling `state.update`.
5.  Apply `filter_f` predicate. Filter out this line if return `False`.
6.  Store the current data line in `data_file.line` object.
7.  Traverse the line with respect to hierarchy spec and store it, using `Hierarchy.traverse` 
Repeat 2 ~ 7 until finish.
8.  If `apply_post_map` is `True`, apply `Hierarchy.apply_post_map`.
9.  Return the value hierarchy dictionary.

```Python
# data/example.csv:
#     Name,Subject,Grade,Rank
#     ...
hierarchy_spec = {name: {subject: [grade, rank]}}
example_file = DataFile('data/example.csv', Line(','), header_lineno=0)
value_hierarchy = HReader(hierarchy_spec).read(example_file)
value_hierarchy  # something like:
#  {'Alice': {'Math': {'Grade': 4.0, 'Rank': 1}, 'CS': {'Grade': 3.8, 'Rank': 2}},
#   'Bob': {'Math': {'Grade': 3.5, 'Rank': 2}, 'CS': {'Grade': 4.0, 'Rank': 1}}
```

## Read Lines
```Python
HReader(<hierarchy spec>, <state>, <filter_f>).read_lines(
  value_lines=<a list of (name => value) dictionaries>,  # representing lines of a file
  apply_post_map=<apply post map or not (bool)>,  # default False
  carry_state=<mutate the input state or not>  # default False
)
```

Almost the same as reading one file above. But instead of opening a file, we have a list of dictionaries representing the lines of a file.

```Python
hierarchy_spec = {name: {subject: [grade, rank]}}
value_lines = [{'Name': 'Alice', 'Subject': 'Math', 'Rank': 1, 'Grade': 4.0},
               {'Name': 'Bob', 'Subject': 'CS', 'Rank': 2, 'Grade': 3.8}]
value_hierarchy = HReader(hierarchy_spec).read_lines(value_lines)
value_hierarchy  
# {'Alice': {'Math': {'Rank': 1, 'Grade': 4.0}}, 
#  'Bob': {'CS': {'Rank': 2, 'Grade': 3.8}}}
```

You can use other packages to produce the data in the above format in `value_lines` and then use this function to do the rest of processing.

## Read Multiple Files

```Python
HReader(<hierarchy spec>, <state>, <filter_f>).read_all(
  data_files=[<data file (DataFile)>], 
  mode=<open file mode>,  # default w
  carry_state=<carry the state across files or not>  # default False
)
```

Read a file in the list at a time. Then merge all produced value hierarchies with `Hierarchy.merge` where the argument `post=True`.