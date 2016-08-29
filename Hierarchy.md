Take a look at the [general idea](https://github.com/law-liet/uniRW/wiki/General-Idea), and [Value](https://github.com/law-liet/uniRW/wiki/Value) first.

## Type

A hierarchy specification of values defines the format of data being read or written.

- Type 1 (`list)`: represents values in the same layer (usually at the bottom).
- Type 2 (`dict`): represents the value in the current layer and sub-hierarchy of next layer.
- Type 3 (`tuple`): similar to Type 2 (not recommended because of lack of testing).

## Spec

A valid hierarchy specification would be a composition of the above three types following these Specs:

- **Spec 1**: only [Value](https://github.com/law-liet/uniRW/wiki/Value) or [StateValue](https://github.com/law-liet/uniRW/wiki/Value) objects or Type 3 objects.
- **Spec 2**: only one key-value pair, i.e. len(list(hierarchy_spec.items())) == 1. For the key-value pair, key must be a GeneralValue object but value can be Type 1,2 or 3 objects.
- **Spec 3**: a 2-tuple, where the left entry can be anything but right entry must be Type 1,2 or 3.

Example of a valid hierarchy specification: (used in later comments)
```Python
{
  name: {
    subject: [
        rank,
        grade
    ]
  }
}
```

Example of a dictionary with respect to that hierarchy:
```Python
{
  'Alice': {
    'Math': {
        'Rank': 1,
        'Grade': 4.0
    },
    'CS': {
        'Rank': 2,
        'Grade': 3.9
    }
  },
  'Bob': {
    'Math': {
        'Rank': 2,
        'Grade': 3.9
    },
    'CS': {
        'Rank': 1,
        'Grade': 4.0
  }
}

```

Some terms:
- "Leaf": the values at the bottom, like grade, rank above.
- "Node": the values not at the bottom, like name, subject above.
- "Branch": a root-to-leaves path, like `{'Name': 'Alice', 'Subject': 'Math', 'Rank': 1, 'Grade': 4.0}`

## Methods

The following methods are usually called by the [reader](https://github.com/law-liet/uniRW/wiki/HReader) or [writer](https://github.com/law-liet/uniRW/wiki/HWriter).

### check

```Python
Hierarchy.check(<hierarchy spec>)  # checks whether input is valid according to specification.
```

### apply post map

```Python
Hierarchy.apply_post_map(
    hierarchy_spec=<hierarchy spec>, 
    value_hierarchy=<value hierarchy (dict)>
    state=<state for post_map (State)>,  # default the constant empty state
)
```

Apply post_map to every value at the "leaf" of value hierarchy.

```Python
hierarchy_spec = {name: {subject: [rank, grade]}}
value_hierarchy = {'Alice': {'Math': {'Rank': 1, 'Grade': 4.0}}}
# suppose rank.post_map and grade.post_map is +1 function
Hierarchy.apply_post_map(hierarchy_spec, State({}), value_hierarchy)
value_hierarchy == {'Alice': {'Math': {'Rank': 2, 'Grade': 5.0}}}  # True
```

### merge

```Python
Hierarchy.merge(
    hierarchy_spec=<hierarchy spec>, 
    value_hierarchy1=<value hierarchy1 (dict)>, 
    value_hierarchy2=<value hierarchy2 (dict)>, 
    post=<apply post or not (bool)>, 
    state=<state maybe used in post map (State)>
)
```

Merge two value hierarchies according to a hierarchy specification. If two data values collide (stored at the same place) at the 'leaf' , apply `reduce_f`. If two data values from two hierarchies are the same at the 'node', merge their sub-hierarchy; otherwise, just add the sub-hierarchy. If `<apply post or not (bool)>=True`, then when apply `reduce_f`, apply `post_map_f` for two values and then apply `post_reduce_f`.

```Python
# Example 1:
hierarchy_spec = {name: {subject: [rank, grade]}}
value_hierarchy1 = {'Alice': {'Math': {'Rank': 1, 'Grade': 4.0}}}
value_hierarchy2 = {'Alice': {'CS': {'Rank': 2, 'Grade': 3.9}}}
merged_hierarchy = Hierarchy_merge(hierarchy_spec, value_hierarchy1, value_hierarchy2)
# 'Alice' == 'Alice', merge the sub-hierarchy 
# 'CS' != 'Math', so add the sub-hierarchy
merged_hierarchy == {'Alice': {'Math': {'Rank': 1, 'Grade': 4.0}, 'CS': {'Rank': 2, 'Grade': 3.9}}}
# Example 2:
hierarchy_spec = {name: [rank, grade]}
value_hierarchy1 = {'Alice': {'Rank': 1, 'Grade': 4.0}}
value_hierarchy2 = {'Alice': {'Rank': 2, 'Grade': 3.9}}
merged_hierarchy = Hierarchy_merge(hierarchy_spec, value_hierarchy1, value_hierarchy2)
# suppose rank.reduce_f = min, grade.reduce_f = max
# 'Alice' == 'Alice', merge the sub-hierarchy
# rank and grade at 'leaf', apply reduce_f
merged_hierarchy == {'Alice': {'Math': {'Rank': 1, 'Grade': 4.0}}
```

**Caution**: Be careful when merging multiple hierarchies with for loops. If `<apply post or not (bool)>=True`, for a value hierarchy, make sure that it applies post map/reduce only once. 

### traverse

```Python
Hierarchy.traverse(
    hierarchy_spec=<hierarchy spec>, 
    line=<line (Line or dict)>, 
    state=<current state (State)>,
    value_hierarchy=<value hierarchy (dict)>
)
```

Store the values with transformations (apply `map_f`) in the [line](https://github.com/law-liet/uniRW/wiki/Input#line) or in the [state](https://github.com/law-liet/uniRW/wiki/State) in the input dictionary (depending on whether it is a [Value](https://github.com/law-liet/uniRW/wiki/Value) or [StateValue](https://github.com/law-liet/uniRW/wiki/Value)) by traversing the hierarchy. Apply merge when values collide.

```Python
hierarchy_spec = {name: {subject: [rank, grade]}}
# line1: "Alice,Math,1,4.0"
value_hierarchy = {}
Hierarchy.traverse(hierarchy_spec, line1, State({}), value_hierarchy)
value_hierarchy  # {'Alice': {'Math': {'Rank': 1, 'Grade': 4.0}}}
# line2: "Alice,CS,2,3.8"
Hierarchy.traverse(hierarchy_spec, line2, State({}), value_hierarchy)
value_hierarchy  # {'Alice': {'Math': {'Rank': 1, 'Grade': 4.0}, 'CS': {'Rank': 2, 'Grade': 3.8}}}
#
# suppose rank is a state value
hierarchy_spec = {name: {subject: [rank, grade]}}
# line: "Alice,Math,4.0"
value_hierarchy = {}
Hierarchy.traverse(hierarchy_spec, line1, State({'Rank': 2}), value_hierarchy)
value_hierarchy  # {'Alice': {'Math': {'Rank': 2, 'Grade': 4.0}}}
```

### flatten

```Python
Hierarchy.flatten(<hierarchy spec>, <value hierarchy (dict)>)
```

Convert a value hierarchy to a list of all "branches" with respect to a hierarchy specification.

```Python
hierarchy_spec = {name: {subject: [rank, grade]}}
value_hierarchy = {'Alice': {'Math': {'Rank': 1, 'Grade': 4.0}}}
value_lines = Hierarchy.flatten(hierarchy_spec, value_hierarchy)
value_lines  
# [
#   {'Name': 'Alice', 'Subject': 'Math', 'Rank': 1, 'Grade': 4.0},
#   {'Name': 'Alice', 'Subject': 'CS', 'Rank': 2, 'Grade': 3.9}
# ]
```

### traverse_lines

This is just the opposite of `flatten`. Grow the hierarchy from a list of "branches". Look at [read_lines](https://github.com/law-liet/uniRW/wiki/HReader#read-lines) in [HReader](https://github.com/law-liet/uniRW/wiki/HReader)

```Python
Hierarchy.traverse_lines(
    hierarchy_spec=<hierarchy spec>,
    value_lines=<a list of (name => value) dictionaries ([dict])>,
    state=<the evolving state for reading (State)>,
    filter_f=<filter function>  # State * Line -> bool (explained in HReader)
)
```
