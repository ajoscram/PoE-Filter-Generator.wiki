The `:generate` command allows you to transform filter files via the usage of [handlers](https://github.com/ajoscram/PoE-Filter-Generator/wiki/Handlers). Once the input has been transformed, its result is output to another filter file. An invocation of it looks like this:

```
> pfg :generate input.filter [output.filter] .handler [option1 option2 optionN]
```

Where:
* `input.filter`: The `.filter` file used as an input for the tool.
* `output.filter`: The name or path to place the output of this tool. Omitting this argument overwrites `input.filter` with the output instead of creating a new file.
* `.handler`: The name of the handler used to modify the filter. Do not forget the `.` before the handler's name.
* `options`: Handlers may receive options, which can be provided after the handler's name. `option1`, `option2` and `optionN` are well... optional. It depends on the handler.

## Chaining handlers

It is possible to execute multiple handlers in a single execution, which is known as a **handler chain**. This is strongly advised if you're always executing the same handlers in the same order. For instance, performing these commands:

```
> pfg :generate input.filter .handler1 option
> pfg :generate input.filter .handler2
> pfg :generate input.filter .handler3
```

Will perform the same transformations as executing a single command with all of them **chained**:

```
> pfg :generate input.filter .handler1 option .handler2 .handler3
```

Even though the outcome is the same, chaining is a lot more performant than invoking `:generate` once per handler.

## Implicit execution

Invoking this command directly is not required, because it is implied when no other command is explicitly used. In other words, writing this:

```
> pfg :generate input.filter...
```

Is equivalent to this:

```
> pfg input.filter...
```