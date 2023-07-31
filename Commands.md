Commands represent the different actions that can be performed by this tool. To invoke a command, use it's name prepended by a colon (`:`):

```
> pfg :command
```

All commands do something different, so it's best to take a look at them separately. You can find them listed in the Wiki's sidebar on the right. If you don't specify a command when using the generator, the [`:generate`](https://github.com/ajoscram/PoE-Filter-Generator/wiki/:generate) command is used implicitly.

## For developers

Commands represent any arbitrary functionality which can be performed by a user. If you're simply interested in adding filter generation functionality take a look at [handlers](https://github.com/ajoscram/PoE-Filter-Generator/wiki/Handlers) instead, which are used by the [`:generate`](https://github.com/ajoscram/PoE-Filter-Generator/wiki/:generate) command. A command is a function with the following signature:

```py
execute(curr_dir: str, args: list[str]) -> None
```

Where:
* `curr_dir` is the current directory the executable or the main script is executing from. Notice this is different from the invocation directory.
* `args` are the arguments passed in by the user through the command line.
* Commands return nothing, as they simply represent an action to execute.

Commands are stored within the [`src/commands` directory](https://github.com/ajoscram/PoE-Filter-Generator/tree/master/src/commands). **Any new commands should be added to this directory**. Additionally, the `__init__.py` file within it contains a Python dictionary called `COMMANDS` with the list of commands available for usage, indexed by name. Commands must be registered to that dictionary so they can be found. If you still have any questions regarding adding new commands, take a look at any other one inside the handlers directory for examples!