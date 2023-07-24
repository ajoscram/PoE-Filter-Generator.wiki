Open a terminal and use the following command to run it:

For `pfg.exe`:
```
> pfg input.filter [output.filter] .handler [option1 option2 optionN] [.handler2 .handlerN]
```

For the source code:
```
> python src/main.py input.filter [output.filter] .handler [option1 option2 optionN] [.handler2 .handlerN]
```

Where:
* `input.filter`: The `.filter` file used as an input for the tool. If your filter has spaces in it's name or path enclose it with `""` (quotation marks). For example: `"input filter with spaces.filter"`.
* `output.filter`: The name or path to place the output of this tool. Sometimes that output is a folder with filters in it, and sometimes it is just another filter. Remember to enclose it with quotation marks if you want spaces in it. Also, this argument is optional (hence why it's inside `[]` in the sample command, you don't actually need to type those). If you omit it, then `input.filter` is used as `output.filter`.
* `.handler`: The name of the handler used to modify the filter. Do not forget the `.` before the handler's name.
* `options`: Handlers may receive options, which can be provided after the handler's name. `option1`, `option2` and `optionN` are well... optional. It depends on the handler.
