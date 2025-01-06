1. Head over to the [latest release](https://github.com/ajoscram/PoE-Filter-Generator/releases/latest) of the tool.

2. Click on `pfg.exe` located under the **assets** section of the release, as shown below highlighted in yellow:

![https://imgur.com/5besISk.png](https://imgur.com/5besISk.png)

3. Download the file through your browser and place it wherever you want, you're done!

4. If you want to be able to invoke PFG from any directory, you must execute the `:path` command. Visit the [`:path` command article](https://github.com/ajoscram/PoE-Filter-Generator/wiki/:path) for more information (it's worth it, trust me).

We're all set up here, head over to the [Usage article](https://github.com/ajoscram/PoE-Filter-Generator/wiki/Usage) to learn how to use the tool.

## For developers

Run the following command to clone the repository:

```
git clone https://github.com/ajoscram/PoE-Filter-Generator.git
```

In case you're new to Git and GitHub I'd like to refer you to an excellent video series by Dan Shiffman called [Git and GitHub for poets](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6ZF9C0YMKuns9sLDzK6zoiV). It will teach you pretty much everything you need to download the repository and start submitting code for addition.

This tool is built in [Python](https://www.python.org/downloads/) which is mandatory for development. Before executing any code, you must install all dependencies used by the tool. This will be explained in the section below.

### Scripts

This project contains some scripts located in the `scripts` directory that should make development easier. To run them you need a Bourne shell, which should be included with [Git for windows](https://git-scm.com/downloads). The important scripts for development are:

* **`install.sh`**: Downloads all project dependencies using `pip`. Make sure to run this script right after cloning the repository because these dependencies are mandatory.

* **`test.sh`**: Executes `pytest` with the project's tests. Passing `report` as an argument to this script will create an HTML test coverage report which can be found on the `htmlcov` directory.

* **`dev.sh`**: Runs the `test.sh` script whenever you save a `.py` file. This requires [Node.js](https://nodejs.org/en) and the [`nodemon package`](https://nodemon.io/) installed on your machine. Passing `report` to this script also opens a tab on your browser with the HTML coverage report.

* **`build.sh`**: Executes `pyinstaller` to create an executable from the source code. Once it's done, you'll find `pfg.exe` in the `build` directory.

And that's about it! You're set for development. Head over to the [Usage article](https://github.com/ajoscram/PoE-Filter-Generator/wiki#usage) to learn how to use the tool.