```
> pfg input.filter [output.filter] .handler [option1 option2 optionN] [.handler2 .handlerN]
```

Where:
* `input.filter`: The `.filter` file used as an input for the tool. If your filter has spaces in it's name or path enclose it with `""` (quotation marks). For example: `"input filter with spaces.filter"`.
* `output.filter`: The name or path to place the output of this tool. Remember to enclose it with quotation marks if you want spaces in it. Omitting this argument places the output on `input.filter`.
* `.handler`: The name of the handler used to modify the filter. Do not forget the `.` before the handler's name.
* `options`: Handlers may receive options, which can be provided after the handler's name. `option1`, `option2` and `optionN` are well... optional. It depends on the handler.

## Other functionality

The previous example made implicit use of the [`:generate` command](https://github.com/ajoscram/PoE-Filter-Generator/wiki/:generate). To use other commands, take a look at the [Commands](https://github.com/ajoscram/PoE-Filter-Generator/wiki/Commands) article.