![https://imgur.com/F2AtoiA.png](https://imgur.com/F2AtoiA.png)

## Introduction

Tala moana, exile! Welcome to the **PoE Filter Generator** wiki. Here you'll find all information regarding this project, whether if you're a user or a project contributor.

#### So first off, what is this thing?

PoE Filter Generator is a command-line tool which allows you to modify or create [Path of Exile](https://www.pathofexile.com/) (or PoE, for short) item filters. You feed it a filter with some extra meta-syntax put in the filter's comments and it outputs a modified version of that filter.

#### Why?

Because maintaining filters for PoE is a pain in the ass. As an [item filter curator myself](https://github.com/ajoscram/PoE-Filter/releases/latest) I realized that at the start of every league I spent way too much time doing filter stuff instead of actually playing the game. I'd find myself slightly altering multiple copies of the same filter for chaos recipe bases or strictness, keeping up with changes to the fluctuating economy later on, and so on. What's worse is that most of the tedious stuff I was doing was very mechanical: copying, pasting and renaming things. Computers are really good at doing that as it turns out.

#### Why should you care?

Keeping your item filter clean and maintainable is hard work, specially if you want something more sophisticated then a single, static filter. **It takes up a LOT of time.** This tool allows you to alter your filter **once** and run a command every time you want changes to take place. Also, [everything is open sourced](https://github.com/ajoscram/PoE-Filter-Generator), so if you'd like to you can modify the code or add new features (which is very easy and highly encouraged). If that's not your cup of tea you can just download the latest version of the tool. Below you'll find instructions on how to install and use it.

#### What features does it have?

* Tag based sub-filtering
* Simple enforcement of strictness
* Real-time economy updating
* Filter modularization via imports
* More to come in the future...

If you have an idea for a possible feature you'd like to see implemented, [let me know via an issue!](https://github.com/ajoscram/PoE-Filter-Generator/issues)

#### How does it work?

When you run your `.filter` file through the Generator, it is broken up into [blocks](https://github.com/ajoscram/PoE-Filter-Generator/wiki/Blocks). Blocks begin on every `Show` or `Hide` line and end right before the next one. You can put [rules](https://github.com/ajoscram/PoE-Filter-Generator/wiki/Rules) on comments, which are used by [handlers](https://github.com/ajoscram/PoE-Filter-Generator/wiki/Handlers). Once a handler matches a rule, it works its magic and modifies your filter.

## Installation

There are three ways you can install this tool:
* [Download the tool's executable](https://github.com/ajoscram/PoE-Filter-Generator/wiki/Download-the-tool's-executable) (recommended for everyone)
* [Clone it via GitHub](https://github.com/ajoscram/PoE-Filter-Generator/wiki/Clone-it-via-GitHub) (recommended for project contributors)
* [Download the source code](https://github.com/ajoscram/PoE-Filter-Generator/wiki/Download-the-source-code) (recommended for stingy programmers who don't want to share 😢)

## Usage

If you've installed everything correctly you should now be able to run the tool. Open a terminal and use the following command to run it:

For `pfg.exe`:
```
> pfg input.filter [output.filter] .handler [option1 option2 optionN] [.handler2 .handlerN]
```

For the source code:
```
> python main.py input.filter [output.filter] .handler [option1 option2 optionN] [.handler2 .handlerN]
```

Where:
* `input.filter`: The `.filter` file used as an input for the tool. If your filter has spaces in it's name or path enclose it with `""` (quotation marks). For example: `"input filter with spaces.filter"`.
* `output.filter`: The name or path to place the output of this tool. Sometimes that output is a folder with filters in it, and sometimes it is just another filter. Remember to enclose it with quotation marks if you want spaces in it. Also, this argument is optional (hence why it's inside `[]` in the sample command, you don't actually need to type those). If you omit it, then `input.filter` is used as `output.filter`.
* `.handler`: The name of the handler used to modify the filter. Do not forget the `.` before the handler's name.
* `options`: Handlers may receive options, which can be provided after the handler's name. `option1`, `option2` and `optionN` are well... optional. It depends on the handler.

## Collaboration

If you're a project contributor or code tinkerer make sure to read every page on this wiki. Each of them includes a **For Developers** section with explanations of the inner workings of the tool.

Thanks for using or contributing to PoE Filter Generator ❤️! I hope it saves you a lot of time, which is best spent farming or theorycrafting builds on PoB.