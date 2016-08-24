A state object defines an initial state and a update function that update the state as the reader read through each line.

```Python
state = State({<inititial state (dict)>}, <update function>)
state.update_func  # <update function>: State * Line -> () with default 'doing nothing' function.
```

Dictionary-like access of current state:

```Python
state = State({'number': 1, 'count': 0})
state['number']  # 1
state['count']  # 0
```

The state is read only by default. Calling `state.release()` removes the read-only lock and `state.lock()` restores the lock. (Not recommended)

```Python
state['count'] += 1  # raise KeyError
state.release()
state['count'] += 1
state.lock()
state['count']  # 1
state['count'] += 1 # raise KeyError
```

The only recommended way to change the state is inside update function, called by the [reader](https://github.com/law-liet/uniRW/wiki/HReader). The input feed to update function in the reader is the current state and the current line being read in a [Line](https://github.com/law-liet/uniRW/wiki/Input) object.

```Python 
def update(state, line):
    state['count'] += 1
    state['number'] = line['number']  # record 'number' in a data line

state = State({'number': 1, 'count': 0}, update)
state.update(line)  # raise KeyError
state.release()
state.update(line)  # where line['number'] == 2
state.lock()
state['count']  # 1
state['number']  # 2
```

**Caution**: some imperative data structure (`list`, `dict`, etc) can be changed even when the state is read-only.

```Python
state = State({'list': []})  # read-only by default
some_list = state['list']  # some_list == []
some_list.append(1)
state['list']  # [1]
```

The state can be hacked to record theoretically everything in the data file. Think more about the data interaction (map/reduce/filter), instead of hacking the state.

