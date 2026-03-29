The `:path` command adds the directory that currently contains PFG to the [Windows user PATH environment varible](https://superuser.com/questions/284342/what-are-path-and-other-environment-variables-and-how-can-i-set-or-use-them), making PFG available globally from any directory without needing to type out the entire path to it every time. In other words this:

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

This command only needs to be executed a single time once you've selected an appropriate directory for PFG. Executing it more than once **does not** modify PATH multiple times.

## Undoing the command

To remove the directory that currently contains PFG from the PATH environment variable, invoke `:path` with the `remove` argument:

```
> pfg :path remove
```