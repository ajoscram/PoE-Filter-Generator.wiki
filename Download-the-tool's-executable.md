1. Head over to the [latest release](https://github.com/ajoscram/PoE-Filter-Generator/releases/latest) of the tool.

2. Click on `poe-filter-generator.exe` located under the **assets** section of the release, as shown below highlighted in yellow:

![https://imgur.com/kY1P9Cs.png](https://imgur.com/kY1P9Cs.png)

3. Download the file through your browser and place it wherever you want, you're done! If you want to be able to call it as a command from any directory keep reading the next steps (it's worth it, trust me). If not, just head back to the Home page and check out [how to use the tool](https://github.com/ajoscram/PoE-Filter-Generator/wiki#usage).

4. Keep track of the directory where you placed your `poe-filter-generator.exe` file. You can do this in Windows by navigating to that directory via the file explorer and clicking the **current directory bar**. Once you click it it should look blue, like this:

![https://imgur.com/TVLWYF4.png](https://imgur.com/TVLWYF4.png)

5. Press **CTRL-C** to copy that path to your clipboard.

6. Open the **Edit the system environment variables** window, by pressing the **Windows key** and typing "env" and selecting it from the list that shows up on the windows search. What you need to look for may change depending on your system language. Press enter and the following window should open:

![https://i.imgur.com/6uypTOh.png](https://i.imgur.com/6uypTOh.png)

7. Click on the button that reads **Environment Variables...**, highlighted in yellow on the previous image.

8. You should now see another window with all your environment variables. There should be a box titled **System Variables** and inside that box a list of variables. Look for the one called **Path**, like so:

![https://imgur.com/kCUc2MX.png](https://imgur.com/kCUc2MX.png)

9. Double click it to bring up yet another window (Windows amirite) with all your current **Path** system variables.

10. Click on the button that reads "New". Press **CTRL-V** to paste the directory to a new entry and press **Enter**. It will look like this:

![https://imgur.com/MNPh7bh.png](https://imgur.com/MNPh7bh.png)


11. Click **Ok** on all three windows to close them and save your changes.

Now no matter from which directory you're in you can always call `poe-filter-generator` as a command.

We're all set up here, head back to the Home page and check out [how to use the tool](https://github.com/ajoscram/PoE-Filter-Generator/wiki#usage).