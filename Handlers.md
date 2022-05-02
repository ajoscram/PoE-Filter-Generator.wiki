Handlers are the pieces of code which use the [rules](https://github.com/ajoscram/PoE-Filter-Generator/wiki/Rules) you put in your filter to modify it. To tell the generator which handler to use, pass the handler's name and any options it needs via the command line, like this:

```
pfg .handler option1 option2 optionN
```

Every handler does something different so it's best to look at each one of them separately:

| Handler  | Description |
| :--- | :--- |
| [`.tag`](https://github.com/ajoscram/PoE-Filter-Generator/wiki/.tag) | Groups similar blocks via tags which can be hidden or shown. |
| [`.strict`](https://github.com/ajoscram/PoE-Filter-Generator/wiki/.strict) | Enforces strictness by hiding blocks. |
| [`.econ`](https://github.com/ajoscram/PoE-Filter-Generator/wiki/.econ) | Modifies blocks to reflect real-time economy changes. |
| [`.import`](https://github.com/ajoscram/PoE-Filter-Generator/wiki/.import) | Allows you to import filters, blocks or lines from other filters. |

## For developers

Implementing a handler is the intended way to modify the behavior of this generator. Ultimately, all the generator really does is split a `.filter` into blocks and pass them to a handler. It is the handler's job to change the contents of the blocks. There is only one function which a handler **must** include:

```
handle(filter: Filter, block: Block, options: list[str]): list[Block]
```

Where:

* `filter` is the filter object which includes all the blocks.
* `block` is the current block to modify. They are fed to the handler one by one in order of appearance.
* `options` is the list of options the user passed through the command line.
* The return type is a list of blocks. These get appended to the output filter once you return them.

If you take a look at the [project's root folder](https://github.com/ajoscram/PoE-Filter-Generator) you'll notice a folder named `handlers`. As the name suggests, this is where all handlers are stored, and most importantly **this is where you should place your own handlers**. When the user types a handler name in the command line, the generator looks inside that folder for it. If it's there, the generator attempts to run the `handle` function in it. Take a look at any other handler inside the [handlers folder](https://github.com/ajoscram/PoE-Filter-Generator/tree/master/handlers) to better understand how to implement them. Thanks for reading!