Once succesfully launced the program the first time, and backed up the files **last.txt**, and **trades.txt** as described in [first run](https://github.com/digital-mine/kraken-data-extractor/wiki/First--run) page, you should keep the trades database up to date.

In order to do so it is enough to launch the program **_"launcher.py"_**, it will automatically execute **_"historical_data.py"_**, that you had previously modified after the first run, as described in [first run](https://github.com/digital-mine/kraken-data-extractor/wiki/First--run) page, and **_"check_double_entries_current.py"_**.

Like this the program will work on a different database, and it will minimize the risk to corrupt the main database.

Once the "small" database has reached the number of 300 000 entries or more, the **_"check_double_entries_current.py"_** program will automatically update the main database.