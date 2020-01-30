Sections are small pieces of your `.filter` file that represent a set of instructions on how to display items. For instance if your `.filter` file looks like this:

```
Show #<- this marks the start of a section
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

Show #<- same as the first
    BaseType "Abandoned Wealth" "The Price of Loyalty" "Wealth and Power"
    Class "Divination Card"
    SetTextColor 0 0 0
    SetBackgroundColor 255 255 255
    SetBorderColor 0 0 0
    SetFontSize 40
```

Then it would have **three** total sections. Whenever this generator is reading your file and it finds a line with `Show` or `Hide`, then it ends the current section and starts a new one. Sections may include **rules**, which are discussed in the [rules](https://github.com/ajoscram/PoE-Filter-Generator/wiki/Rules) page of this Wiki.

## For developers

Sections are a collection of lines and [rules](https://github.com/ajoscram/PoE-Filter-Generator/wiki/Rules) automatically extracted for you by the `Generator` object called in [`generate.py`](https://github.com/ajoscram/PoE-Filter-Generator/blob/master/generate.py), so you don't actually need to build any sections yourself. It is however important that you know what you can do with them. The `Section` class offers the following methods:

* `is_empty()`: Returns `true` if the section has no lines, `false` if any.
* `append(line: str)`: Appends the line at the end of the section. If any rules are present in the line, they are extracted. Multi-line strings are not allowed.
* `remove(pattern: str)`: Removes all lines which include the specified pattern outside comments in them. If the line(s) included any rules, they are removed as well.
* `comment(pattern: str)`: Comments out every line with the specified pattern outside comments in them.
* `uncomment(pattern: str)`: Removes the left-most # (hashtag) in every line that has the pattern inside a comment.
* `swap(pattern, line)`: Swaps out every line with the specified pattern outside comments in them for the line provided. Multi-line strings are not allowed.

If you'd like to access any data in a section it can be done so via these properties:

* `line_number`: Represents the line number of the first line in the section.
* `lines`: A list containing all the lines in the section. **Do not modify this list directly**, use the Section methods instead.
* `rules`: A list containing all rules extracted from the lines in the section. This gets updated automatically as lines are appended, removed or swapped; so **don't modify it directly** as well.

Errors in sections raise a `SectionError` exception. They have a `line_number` property which is the line number where the error occurred, and a `message` property which includes the error message to display on the screen.

If you'd like to see the `Section` and `SectionError` class code,  you can do so right [here](https://github.com/ajoscram/PoE-Filter-Generator/blob/master/classes/section.py).