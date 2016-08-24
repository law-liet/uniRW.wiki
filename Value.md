Take a look at the [general idea](https://github.com/law-liet/uniRW/wiki/General-Idea) first.

## Value & StateValue

A Value or StateValue object describes the data value that we want to store in our dictionary. The only difference between Value and StateValue is that Value descripes the data value from a line, while StateValue descripes the data value from the state.

```Python
Value(  # or StateValue
    name='<value name>',  # usually the same as column name in header, or name of a state variable
    map_f=<map function>,  # transformation: State * 'a -> 'b  with default identity function.
    reduce_f=<reduce function>,  # reduction: 'b * 'b -> 'b  with default replacing old values with new values.
    post_map_f=<post map function>,  # transformation after finish reading: State * 'a -> 'b  with same default as map_f
    post_reduce_f=<post reduce function>,  # reduction (across files) after finish reading: 'b * 'b -> 'b  with same default as reduce_f
    to_string=<to str function>  # to string (for printing): 'b -> str  with default str
)
```

For example, suppose we want to record the maximum of average grade across grade books.

```Python
from operator import add
from numpy import mean

grade = Value(
    name='Grade',  # feed line['Grade']
    map_f=lambda _, x: [float(x)],  # convert to a list of float
    reduce_f=add,  # append the lists of grades
    post_map_f=lambda _, x: mean(x),  # taking the average
    post_reduce_f=max,  # taking the max across files
)
```
Suppose the lines of a file are ranked, we want to record the rank.
```Python
# suppose the lines are in descending order.
def update(state, _):
    state['Rank'] += 1

state = State({'Rank': 0}, update)

# Then we may have this state value.
rank = StateValue(
    name='Rank',  # feed state['Rank']
    reduce_f=min  # record the highest rank
)