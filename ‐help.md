The `-help` command receives a search term and displays information about it in the command line. The terms available are the same as any article listed on the Wiki's sidebar, which includes any [handler](./Handlers) or [command](./Commands). For example, requesting help for the [`-generate` command](./-generate) would look like this:

```
> pfg -help -generate
```

After invocation, the contents of the `-generate` wiki article will be displayed on the screen. Passing no arguments to `-help` displays the contents of the [Usage article](./Usage) instead.