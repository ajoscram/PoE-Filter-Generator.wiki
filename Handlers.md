Handlers are the pieces of code responsible for actually changing the lines in your filter. They receive all the section data from the generator and modify it. Every handler does something different so it's best to look at each one of them separately. Here's the list of the currently supported handlers:

| Handler  | Description |
| :--- | :--- |
| [`.chaos`](https://github.com/ajoscram/PoE-Filter-Generator/wiki/.chaos) | Makes chaos recipe filters. |
| [`.strict`](https://github.com/ajoscram/PoE-Filter-Generator/wiki/.strict) | Makes filters which enforce strictness. |
| [`.econ`](https://github.com/ajoscram/PoE-Filter-Generator/wiki/.econ) | Modifies a filter to reflect real-time economy changes. |

You can click on their names or on the sidebar to the right of this wiki to learn how to use each handler separately.

To tell the generator which handler to use, simply pass the handler's name and any options it needs via the command line, like this:

```
.handler option1 option2 optionN
```

For more information on how to use the generator please view the [usage section of the home page](https://github.com/ajoscram/PoE-Filter-Generator/wiki#usage).

## For developers

Implementing a handler is the intended way to modify the behavior of this generator. Ultimately, all the generator really does is read a `.filter` file, split it into sections (which in turn extract all the rules in them) and pass them to a handler. It is actually the handler's job to change the contents of the sections and write them to an output file. There is only one function which a handler **must** include:

```
handle(filepath:str, sections: list, options:list = [])
```

Where `filepath` is the output file's filepath passed through the command line, `sections` is the list of all sections in the input file and `options` is the list of options the user passed through the command line. Obviously you may add any other auxiliary functions or data structures you want within the handler's file. This is actually done for the [`.econ` handler](https://github.com/ajoscram/PoE-Filter-Generator/blob/master/handlers/econ.py). 

If you take a look at the [project's root folder](https://github.com/ajoscram/PoE-Filter-Generator) you'll notice a folder named `handlers`. As the name suggests, this is where all handlers are stored, and most importantly **this is where you should place your own handlers**. When the user types a handler name in the command line like `.handler`, the generator looks inside that folder for `handler.py` and, if it's there, attempts to run the `handle` function in it.

If you want to report errors to your users you must raise a [`HandlerError`](https://github.com/ajoscram/PoE-Filter-Generator/blob/master/classes/handler_error.py). They have a `line_number` property which is the line number where the error occurred, and a `message` property which includes the error message to display on the screen. If you'd like to create your own custom errors **they must inherit from this class to be shown properly**.

If you'd like, take a look at any other handler inside the [handlers folder](https://github.com/ajoscram/PoE-Filter-Generator/tree/master/handlers) to better understand how to implement handlers. Thanks for reading!