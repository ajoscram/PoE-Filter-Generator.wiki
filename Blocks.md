Blocks are a collection of lines within your filter file that represent a set of instructions on how to display items. For instance, if your filter looks like this:

```
Show #<- this marks the start of a block
    BaseType "House of Mirrors" "The Demon" "The Doctor" "The Fiend"
    Class "Divination Card"
    SetTextColor 255 0 0
    SetBackgroundColor 255 255 255
    SetBorderColor 0 0 0
    SetFontSize 45

Hide #<- this too
    BaseType "The Immortal" "Succor of the Sinless"
    Class "Divination Card"
    SetTextColor 255 0 0
    SetBackgroundColor 255 255 255
    SetBorderColor 0 0 0
    SetFontSize 40

Show #<- this is also a block
    BaseType "Abandoned Wealth" "The Price of Loyalty"
    Class "Divination Card"
    SetTextColor 0 0 0
    SetBackgroundColor 255 255 255
    SetBorderColor 0 0 0
    SetFontSize 40
```

Then it would have **three** total blocks. Whenever this generator is reading your file and it finds a line with `Show` or `Hide`, then it ends the current block and starts a new one. Lines within a block may include **rules**, which are discussed in the [rules](https://github.com/ajoscram/PoE-Filter-Generator/wiki/Rules) page of this Wiki.

## For developers

Blocks are a simply a collection of lines. Lines contain the actual [rules](https://github.com/ajoscram/PoE-Filter-Generator/wiki/Rules) used by [handlers](https://github.com/ajoscram/PoE-Filter-Generator/wiki/Handlers) to modify the filter. All of these are automatically extracted for you when filters are loaded in, so you don't actually need to build any blocks yourself.

Blocks have the following properties:

* `line_number`: Represents the line number of the first line in the section.
* `lines`: A list containing all the lines in the section.

If you'd like to learn more about blocks, take a look at their [class code](https://github.com/ajoscram/PoE-Filter-Generator/blob/master/src/core/block.py).