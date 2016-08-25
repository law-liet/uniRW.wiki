Before going into how **uniRW** works, here are a few questions to think about.

## Q1. What is a common format of data files?
A common data file usually looks like a spreadsheet, in which each line is separated by consistent delimiters, or at least can be split by a regular expression.

For example, a CSV (Comma Separated File) looks like:
```
Name,Subject,Grade,Rank
Alice,Math,4.0,1
Bob,CS,3.8,2
```

But, some CSV files use delimiters besides commas, such as tabs:
```
Name    Subject    Grade    Rank
Alice   Math       4.0      1
Bob     CS         3.8      2
```

Moreover, some files may not even have a consistent delimiter, such as varied spaces. Each line has to be split by a regular expression (`\s+` in this case). 
```
Name  Subject    Grade   Rank
Alice  Math   4.0     1
Bob   CS    3.8     2
```

Anyway, we want to generalize the processing of this kind of data files.

## Q2. How do we want to read data files?

A similar question to ask is how we want to store the data for convenient usage.

In python, dictionaries are convenient structures for expressing key-value or hierarchical relationships of data. Also, dictionary comprehension allows easy structure transformations. So, I think python dictionary is a reasonable choice for storing the data.
```
{
  'Alice': {
      'Math': {
          'Grade': 4.0,
          'Rank': 1
      }
  }
}
```
### Q2.1 What is a simple reading? (transformation or mapping)

Most of the time, we want to transform a data value before storing in our dictionary. For example, we want to convert every number from raw `str` type to `float` type or `int` type, or we want to remove some useless characters. Generally, we want to define how to transform each data value depending on the context.

```Python
# Name,Rank,Grade
# Alice,1,4.0
{'Alice': 
  {
    'Rank': 1,  # instead of raw string '1'
    'Grade': 4.0  # instead of raw string '4.0'
  }
}
```

### Q2.2 What is a slightly more complicated reading? (reduction)

Usually, we may also have data value collisions depending on how we store the data. For example, a student may have multiple grades in the same grade book. We need to decide how to deal with multiple grade values, such as only recording the maximum, or recording a list containing or the grades. Generally, we need to define how to reduce colliding values into one to be stored.

```Python
# Name,Rank,Grade
# Alice,1,4.0
# Alice,2,3.8
{'Alice': 
  {
    'Rank': 1,  # min(1, 2)
    'Grade': 4.0  # max(3.8, 4.0)
  }
}
```

### Q2.3 What is a even more complicated reading? (state)

Sometimes, not uncommonly, we need to read something outside of each line of the data files. For example, some data files contains lines sorted in some order, and we may need to record the rank of each line based on the position of each line instead of the data values. In this case, we need to keep track of the line number. Also, sometimes how we process the current line depending on the lines we processed previously. In this case, we also need to keep track of something during reading. Generally, we may want to define an evolving state as we read the file line by line.

```Python
# Name,Grade
# Alice,4.0  
# Bob,3.8
{'Alice': 
  {
    'Rank': 1,  # line number 1
    'Grade': 4.0
  },
 'Bob': 
  {
    'Rank': 2,  # line number 2
    'Grade': 3.8
  },
}
```