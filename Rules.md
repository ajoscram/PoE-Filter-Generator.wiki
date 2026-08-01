Rules are the extra bits you need to put into your filter files inside comments to tell the generator how to modify your filter. Their syntax looks like this:

```
#.name [description]
```

Where `name` is the name of the rule and `description` is anything the rule needs to give the generator some extra information. The name and description you must provide will change from rule to rule, so remember to check out the [rule handlers](./Handlers) article to learn more about each supported rule. You can put multiple rules in the same line separated by a `.` (period):

```
#.rule1 description1 .rule2 description2
```

Rules are bound to the [block](./Blocks) that contains them, and they are only allowed to modify the text of the block they are bound to. For instance, take a look at this filter:

```
Show
#.rule1 some description to this rule .rule2
    BaseType "House of Mirrors" "The Demon" "The Doctor"
    Class "Divination Card"

#.rule3 description
Show#.rule4
    BaseType "The Immortal" "Succor of the Sinless"
    Class "Divination Card" #.rule5.rule6
```

`rule1`, `rule2` and `rule3` are bound to the first block, whereas `rule4`, `rule5` and `rule6` are bound to the second block.

**Beware!** The generator will ignore rules on comments that don't start with `#.`:

```
Show # this comment invalidates this rule -> #.ignored_rule
    ...
```

Finally, if you make any mistakes then the generator will let you know. Errors returned by the generator look like this in your command line:

```
ERROR: An error message

        On line: line number with the erroneous rule
        On file: the path to the filter file where the error happened

Use -help or -h for more information.
```

## Comment Rules

Adding a rule whose name is `#` is a **comment rule**. Rules declared after a comment rule are ignored. For instance:

```
#.rule_1 .# .rule_2
```

`rule_1` applies normally because it appears **before** the comment rule. `rule_2` on the other hand is **ignored** because it appears **after** the comment rule.

## For developers

Rules are automatically extracted from lines whenever a new `Line` object is created, which is done for you by the Generator. This means you don't need to create new rules or modify existing ones, only consult them. Rules have the following properties:

* `line_number`: The line number where the rule was encountered in the filter.
* `name`: The name of the rule.
* `description`: The description of the rule.

If you'd like to learn more about rules, you can consult their [class code](https://github.com/ajoscram/PoE-Filter-Generator/blob/master/src/core/rule.py).