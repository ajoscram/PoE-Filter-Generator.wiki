## What are handlers?
Handlers are the pieces of code responsible for actually changing the lines in your filter. They receive the Section data and modify it. Every handler does something different so it's best to look at each one of them separately. If you're a developer you can find more information below regarding how to implement your own handlers. Anyway, here's the list of the currently supported handlers:

### .chaos

Handles creation of **chaos recipe** sub-filters. If you've ever tried to do the chaos recipe orderly, you've probably noticed that it is better to have a separate filter for each gear piece type: armours, gloves boots and so on. This filter handler does that: it creates one or many subfilters with only one type shown per filter, without you manually having to recreate them every time you change your base filter.

#### Usage in the `.filter` file:
```
#This is a filter section
Show
#.chaos: option1
    ...

#Another section
Show
#.chaos: option2
    ...

#Yet another section
Show
#.chaos: optionN
    ...
```

#### Usage in the command line:
```
.chaos option1 [option2 optionN]
```

Every option listed in the command line will create a different `.filter` file, where each one will show only sections tagged with one option and hide the rest. For instance in the example above if you called the generator with all three options then a folder will be created with `option1.filter`, `option2.filter`, and `optionN.filter` in it. If a single option were passed then one only file would be created instead, without any folders. This doesn't hide/show sections that you didn't use a `.chaos` rule on, obviously.

### .strict

Handles **strictness** in a filter via a number. The higher the number you put on a section, the more strict that section should be. Use it to hide sections that you don't want shown later on in the league without having to go through the filter yourself.


#### Usage in the `.filter` file:
```
#This is not a very strict filter section
Show
#.strict: 1
    ...

#This is a somewhat strict filter section
Show
#.strict: 2
    ...

#This is a very strict filter section
Show
#.strict: 3
    ...
```

#### Usage in the command line:
```
.strict 1 [2 3]
```

The number given through command line is used to hide all sections with a lower value than it, and the rest are shown. If you give it multiple numbers then it will make a folder with `.filter` files, each one with every number threshold listed. What each number threshold represents is up to you, you may add as many as you like. Sections without a `.strict` rule will not be taken into account, obviously.

### .econ

Handles real-time **economy** filter modification. If you're playing a trade league it is beyond tedious having to make economy adjustments to your filter, and if you're really serious about your filter it is impossible to do so by hand. This handler basically changes the `BaseType` line of every section to actually match the economy as seen on [poe.ninja](https://poe.ninja).

#### Usage in the `.filter` file:
```
#This section shows something that cost more than n chaos
Show
#.econ: something n
    ...

#This section shows something that cost more than m chaos but less than n chaos
Show
#.econ: something m n
    ...

##This section shows something that costs less than m chaos
Show
#.econ: something 0 m
    ...
```
Where `m` and `n` are just integer numbers, and `m` is smaller than `n`. `something` on the other hand can be one of the following:

| Something  | Item Type |
| :---: | :--- |
| `cur` | Currency |
| `fra` | Fragments |
| `oil` | Oils |
| `inc` | Incubators |
| `sca` | Scarabs |
| `fos` | Fossils |
| `res` | Resonators |
| `ess` | Essences |
| `div` | Divination Cards |
| `pro` | Prophecies |
| `bea` | Beasts |
| `wat` | Watchstones |

For example lets assume you added the rule `.econ: div 10 100`. This would put all divination cards which cost between 10c and less than 100c in the `BaseType` line of the section. **If your section has no `BaseType` line then it would do nothing**, so please do remember to add one. Also keep in mind that the previous `BaseType` line is completely removed, including comments and most importantly **other rules**.

#### Usage in the command line:
```
.econ [std / hc]
```
If you call `.econ` without any parameters, then the current softcore temporal league is queried on [poe.ninja](https://poe.ninja). If `hc` is provided then the hardcore variant of the temporal league is queried instead. Finally if `std` is provided then softcore standard is queried. Note that hardcore standard is actually not supported by [poe.ninja](https://poe.ninja), so that option is not taken into account here as well. If that changes let me know and I'll add it. Currently, if you write both `std` and `hc` then `std` takes precedence over `hc`.

## For developers 