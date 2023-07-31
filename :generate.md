The `:generate` command allows you to transform filter files via the usage of [handlers](https://github.com/ajoscram/PoE-Filter-Generator/wiki/Handlers). The output is another filter file with it's contents transformed, depending on the handlers passed in. An invocation of it looks like this:

```
> pfg :generate input.filter [output.filter] .handler [option1 option2 optionN] [.handler2 .handlerN]
```

Where:
* `input.filter`: The `.filter` file used as an input for the tool.
* `output.filter`: The name or path to place the output of this tool. Omitting this argument overwrites `input.filter` with the output.
* `.handler`: The name of the handler used to modify the filter. Do not forget the `.` before the handler's name.
* `options`: Handlers may receive options, which can be provided after the handler's name. `option1`, `option2` and `optionN` are well... optional. It depends on the handler.

## Implicit execution

Invoking this command directly is not required, because it is implied when no other command is explicitly used. In other words, writing this:

```
> pfg :generate input.filter...
```

Is equivalent to this:

```
> pfg input.filter...
```