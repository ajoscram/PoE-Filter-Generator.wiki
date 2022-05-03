If you're here you probably don't need too much of a walkthrough, so here's the clone command:

```
> git clone https://github.com/ajoscram/PoE-Filter-Generator.git
```

In case you're new to Git and GitHub I'd like to refer you to an excellent video series by Dan Shiffman called [Git and GitHub for poets](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6ZF9C0YMKuns9sLDzK6zoiV). It will teach you pretty much everything you need to download the repository and start submitting code for addition.

Once you're set up, you might've noticed the project is written in Python. There's only one dependency and that is [`requests`](https://requests.readthedocs.io/en/master/), a library used to make HTTP requests to [poe.ninja](https://poe.ninja)'s API. It's available for download via Python's `pip`:

```
> pip install requests
```

The entry point for the application is the `generate.py` script located in the root directory.

And that's about it, you're set! Head back to the Home page and check out [how to use the tool](https://github.com/ajoscram/PoE-Filter-Generator/wiki#usage).