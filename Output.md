## OutputLine
An OutputLine object describes the delimiter, starting character and ending character of a data line that will be written to an output file.

```Python
output_line = OutputLine('<delimiter>', '<starting character>', '<ending character>')
output_line.delimiter  # '<delimiter>'
output_line.start_char  # '<starting character>' with default ''
output_line.end_char  # ''<ending character>' with default '\n'
```

Convert a list of values to a data line:

```Python
output_line = OutputLine(',', '$')
output_line.get_line(['Alice', 'Math', '4.0', '1'])  # '$Alice,Math,4.0,1\n'
```

## OutputFile
An OutputFile object describes the file name, the output line, header, foreword and epilogue of an output file which a [writer](https://github.com/law-liet/uniRW/wiki/HWriter) writes to.

```Python
output_file = OutputFile('<file name/path>', <OutputLine object>, [<header>], [<foreword>], [<epilogue>])
output_file.file_name  # '<file name/path>'
output_file.line  # <OutputLine object>
output_file.header  # [<header>] with default []
output_file.foreword  # [<foreword>] with default []
output_file.epilogue  # [<epilogue>] with default []
```

The [writer](https://github.com/law-liet/uniRW/wiki/HWriter) will print the `foreword`, one element a line, at the beginning of the output file.
Then if `header` is not specified, the [writer](https://github.com/law-liet/uniRW/wiki/HWriter) will print the names of columns.
The [writer](https://github.com/law-liet/uniRW/wiki/HWriter) will print the `epilogue`, one element a line, at the end of the output file.

```Python
# output/new_example.csv:
#     some foreword
#     Name,Subject,Grade,Rank
#     Alice,Math,4.0,1
#     some epilogue
output_file = OutputFile('output/new_example.csv', OutputLine(','), foreword=['some foreword'], epilogue=['some epilogue'])
```