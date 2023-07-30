The `:generate` command receives a filter file and a sequence of [handler](https://github.com/ajoscram/PoE-Filter-Generator/wiki/Handlers) names as inputs to generate a new filter. Invoking this command directly is not required, because it is implied when no command is explicitly used. In other words, writing this on the command line:

```
> pfg :generate input.filter...
```

Is equivalent to:

```
> pfg input.filter...
```

Because of this, visiting the [Usage](https://github.com/ajoscram/PoE-Filter-Generator/wiki/Usage) article should provide enough guidance on the usage of this command.