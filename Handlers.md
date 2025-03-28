Handlers are the pieces of code which use the [rules](https://github.com/ajoscram/PoE-Filter-Generator/wiki/Rules) you put in your filter to modify it. To tell the generator which handler to use, pass the handler's name and any options it needs via the command line, like this:

```
> pfg input.filter .handler option1 option2 optionN
```

Every handler does something different so it's best to look at each one of them separately. You can find them listed in the sidebar on the right. Some notable handlers you might find important are:

| Handler  | Description |
| :--- | :--- |
| [`.strict`](https://github.com/ajoscram/PoE-Filter-Generator/wiki/.strict) | Enforces strictness by hiding blocks. |
| [`.econ`](https://github.com/ajoscram/PoE-Filter-Generator/wiki/.econ) | Modifies blocks to reflect real-time economy changes. |
| [`.import`](https://github.com/ajoscram/PoE-Filter-Generator/wiki/.import) | Allows you to import filters, blocks or lines from other filters. |

## For developers

Implementing a handler is the intended way to modify the behavior of this generator. Ultimately, all the generator really does is split a `.filter` into blocks and pass them to a handler. It is the handler's job to change the contents of the blocks. There is only one function which a handler **must** include:

```py
handle(block: Block, context: Context) -> list[str]
```

Where:

* `block` is the current block to modify. They are fed to the handler one by one in order of appearance.
* `context` is a [`Context`](https://github.com/ajoscram/PoE-Filter-Generator/blob/master/src/handlers/context.py) object. It includes the filter object with all blocks contained and the options passed by the user through the command line. Some handlers may override this behavior by overriding `Context` with new functionality.
* The return type is a list of strings, which are the raw lines modified by the handler. These get appended to the output filter once you return them.

Handlers are stored within the [`src/handlers` directory](https://github.com/ajoscram/PoE-Filter-Generator/tree/master/src/handlers). **Any new handlers should be added to this directory**.

The `__init__.py` file within this directory contains a Python dictionary called `HANDLERS` with the list of handlers available for usage, indexed by name. Handlers must be registered to that dictionary for the Generator to find them. `__init__.py` also contains a dictionary for context initializers called `CONTEXT_INITIALIZERS` which declares an object initializer on a per-handler basis. If your handler implements a `Context` subclass it should be listed there. If not, then the base `Context` is sufficient.

If you still have any questions regarding adding new handlers, take a look at any other one inside the handlers directory for examples!