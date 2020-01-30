![https://imgur.com/F2AtoiA.png](https://imgur.com/F2AtoiA.png)

## Introduction

Tala moana, exile! Welcome to the **PoE Filter Generator** wiki. Here you'll find all information regarding this project, whether if you're a user or a project contributor.

#### So first off, what is this thing?

PoE Filter Generator is a command-line tool which allows you to modify or create [Path of Exile](https://www.pathofexile.com/) (or PoE, for short) item filters. You feed it a filter with some extra meta-syntax put in the filter's comments and it outputs a modified version(s) of that filter.

#### Why?

Because maintaining filters for PoE is a pain in the ass. As an [item filter curator myself](https://github.com/ajoscram/PoE-Filter/releases/latest) I realized that at the start of every league I spent way too much time doing filter stuff instead of actually playing the game. I'd find myself slightly altering multiple copies of the same filter for chaos recipe bases or strictness, keeping up with changes to the fluctuating economy later on, and so on. What's worse is that most of the tedious stuff I was doing was very mechanical: copying, pasting and renaming things among a collection of filters. Computers are really good at doing that as it turns out; and oh boy there's so much more they can do.

#### Why should you care?

If you value your own item filter and your time there is no downside to using this tool. The point **is** to save time. All you need to do is alter your filter **once** and run a command every time you want changes to take place. Also, [everything is open sourced](https://github.com/ajoscram/PoE-Filter-Generator), so if you'd like to you can modify the code or add new features (which is very easy and highly encouraged). If that's not your cup of tea you can just download the latest version of the tool. Below you'll find instructions on how to install and use it.

#### What features does it have?

Currently there's three major features, but this is bound to change in the near future given how streamlined the process for adding new features is. The features are:

* Generation of chaos recipe sub-filters from a base filter
* Simple enforcement of strictness
* Real-time economy updating (my favorite)

## Installation

There are three ways you can install this tool:

* [Download the tool's executable](https://github.com/ajoscram/PoE-Filter-Generator/wiki/Download-the-tool's-executable) (recommended for everyone)
* [Clone it via GitHub](https://github.com/ajoscram/PoE-Filter-Generator/wiki/Clone-it-via-GitHub) (recommended for project contributors)
* [Download the source code](https://github.com/ajoscram/PoE-Filter-Generator/wiki/Download-the-source-code) (recommended for stingy programmers who don't want to share 😢)

## Usage

If you've installed everything correctly you should now be able to run the tool. Open a terminal and use the following command to run it:

For `pfg.exe`:

```
pfg input.filter [output.filter] .handler [option1 option2 optionN]
```

For the source code:

```
python generate.py input.filter [output.filter] .handler [option1 option2 optionN]
```

Where:
* `input.filter`: The `.filter` file used as an input for the tool. If your filter has spaces in it's name or path enclose it with `""` (quotation marks). For example: `"input filter with spaces.filter"`.
* `output.filter`: The name or path to place the output of this tool. Sometimes that output is a folder with filters in it, and sometimes it is just another filter. Remember to enclose it with quotation marks if you want spaces in it. Also, this argument is optional (hence why it's inside `[]` in the sample command, you don't actually need to type those). If you omit it, then `input.filter` is used as `output.filter`.
* `.handler`: The name of the handler used to modify the filter. Handlers may receive options, which can be provided after the handler's name. `option1`, `option2` and `optionN` are well... optional. It depends on the handler. Do not forget the `.` before the handler's name.

In summary, when you run your `.filter` file through the Generator it is broken up into [sections](https://github.com/ajoscram/PoE-Filter-Generator/wiki/Sections). Sections begin on every `Show` or `Hide` line and end right before the next one. You can put [rules](https://github.com/ajoscram/PoE-Filter-Generator/wiki/Rules) inside sections on comments, which are used by [handlers](https://github.com/ajoscram/PoE-Filter-Generator/wiki/Handlers).

At this point you're probably wondering WTF a handler is. They are just **the** code that changes your filter. You can only pass one handler to the Generator at a time. These are the currently available handlers:

| Handler  | Description |
| :--- | :--- |
| [`.chaos`](https://github.com/ajoscram/PoE-Filter-Generator/wiki/.chaos) | Makes chaos recipe filters. |
| [`.strict`](https://github.com/ajoscram/PoE-Filter-Generator/wiki/.strict) | Makes filters which enforce strictness. |
| [`.econ`](https://github.com/ajoscram/PoE-Filter-Generator/wiki/.econ) | Modifies a filter to reflect real-time economy changes. |

You can click on their names or on the sidebar to the right of this wiki to learn how to use each handler separately. They're fairly similar so you'll get the hang of it in no time.

If you want to learn how to add rules to your filter, click [here](https://github.com/ajoscram/PoE-Filter-Generator/wiki/Rules) for the full reference on rules.

If you feel completely lost right now I recommend reading each page on the wiki starting from the [Sections](https://github.com/ajoscram/PoE-Filter-Generator/wiki/Sections) page on the wiki's sidebar on the left. Those pages are a lot more thorough than this summary.

If you're a project contributor or code tinkerer those pages are pretty much a mandatory read, as each includes a **For Developers** section with explanations of the inner workings of the tool.

Thanks for using or contributing to PoE Filter Generator ❤️! I hope it saves you a lot of time, which is best spent farming or theorycrafting builds on PoB.