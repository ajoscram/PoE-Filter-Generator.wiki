Rules are the extra bits you need to put into your `.filter` files inside comments to make them work with this generator. Their syntax is pretty simple:

```
#.name:description
```

Where `name` is the name of the rule and `description` is anything the rule needs to give the generator some extra information. Some rules may omit the description, in which case they would look just like `#.name`. The name and description you'll need to provide will change from rule to rule, so remember to check out the [rule handlers](https://github.com/ajoscram/PoE-Filter-Generator/wiki/Handlers) section to learn more about each natively supported rule type.

You can put multiple rules in the same line if you like, simply separate them with a `.` (period), like this:

```
#.rule1:description1 .rule2:description2
```

When you type rules into your filter they are bound to a particular section within it. If you don't remember what sections are, take a look at their [wiki page](https://github.com/ajoscram/PoE-Filter-Generator/wiki/Sections) for a refresher. Rules can only modify the behavior of the section they are bound to. For instance take a look at this filter:

```
Show
#.rule1:some description to this rule .rule2
    BaseType "House of Mirrors" "The Demon" "The Doctor"
    Class "Divination Card"

#.rule3:description
Show#.rule4
    BaseType "The Immortal" "Succor of the Sinless"
    Class "Divination Card" #.rule5.rule6
```

`rule1`, `rule2` and `rule3` are bound to the first section, whereas `rule4`, `rule5` and `rule6` are bound to the second section. As you can see, you can put rules on any line you want you want inside a section, as long as you stick to the syntax and remember where sections start and end.

If you make any syntax mistakes then the generator will let you know. Errors returned by the generator look like this in your command line:

```
ERROR: An error message

        On line: line number where the error happened in your filter

Use -help or -h for more information.
```

Rules are important because they tell **handlers** how to modify your filter. To learn about handlers go to [their wiki page](https://github.com/ajoscram/PoE-Filter-Generator/wiki/Handlers).

## For developers

Rules are automatically extracted from sections whenever a new line is a added to them, so for the most part you don't need to create new rules or modify existing ones, only consult them. Rules have the following properties:

* `line_number`: The line number where the rule was encountered in the filter.
* `name`: The name of the rule.
* `description`: The description of the rule.

Errors in rules raise a `RuleError` exception. They have a `line_number` property which is the line number where the error occurred, and a `message` property which includes the error message to display on the screen.

If you'd like to see the `Rule` and `RuleError` class code,  you can do so right [here](https://github.com/ajoscram/PoE-Filter-Generator/blob/master/classes/rule.py).