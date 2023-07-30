The `:path` command adds the directory that currently contains PFG to the [Windows user PATH environment varible](https://superuser.com/questions/284342/what-are-path-and-other-environment-variables-and-how-can-i-set-or-use-them), making it so that PFG is available globally from any directory without needing to type out the entire path to it every time. In other words this:

```
> C:/long/path/to/pfg ...
```

Can be shortened to:

```
> pfg ...
```

To invoke it, simply run:

```
> C:/long/path/to/pfg :path
```

This command only needs to be executed a single time once you've selected an appropriate directory for PFG. Executing it more than once does not add the path many times to PATH.