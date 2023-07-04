## Setup
If you're here you probably don't need too much of a walkthrough, so here's the clone command:

```
> git clone https://github.com/ajoscram/PoE-Filter-Generator.git
```

In case you're new to Git and GitHub I'd like to refer you to an excellent video series by Dan Shiffman called [Git and GitHub for poets](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6ZF9C0YMKuns9sLDzK6zoiV). It will teach you pretty much everything you need to download the repository and start submitting code for addition.

This tool is built in [Python](https://www.python.org/downloads/) which is mandatory for development. Before executing any code, you must install all dependencies used by the tool. This will be explained in the section below. The entry point for the application is the `main.py` script located in the `src` directory.

## Scripts

This project contains some scripts located in the `scripts` directory that should make development easier. To run them you need a Bourne shell, which should be included with [Git for windows](https://git-scm.com/downloads). The important scripts for development are:

* **`install.sh`**: Downloads all project dependencies using `pip`. Make sure to run this script right after cloning the repository because these dependencies are mandatory.

* **`test.sh`**: Executes `pytest` with the project's tests. Passing `rep` as an argument to this script will create an HTML test coverage report which can be found on the `htmlcov` directory.

* **`dev.sh`**: Runs the `test.sh` script whenever you save a `.py` file. This requires [Node.js](https://nodejs.org/en) and the [`nodemon package`](https://nodemon.io/) installed on your machine. Passing `rep` to this script also opens a tab on your browser with the HTML coverage report.

* **`build.sh`**: Executes `pyinstaller` to create an executable from the source code. Once it's done, you'll find `pfg.exe` in the `build` directory.

And that's about it, you're set! Head back to the Home page and check out [how to use the tool](https://github.com/ajoscram/PoE-Filter-Generator/wiki#usage).