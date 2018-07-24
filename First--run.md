**You need python 3 64 bits to properly use this program**

Due to the fact that with the first run of the program _**"historical_data.py"**_ we are going to download all the trades ever being made at KRAKEN.COM, and build our own database, this procedure will take time, and patience.

First of all, before launch the program for the first time, you should create the file **last.txt** in the same folder of this program,it will store , and save the last UNIX datetime number for further usage of the _**"historical_data.py"**_ program, in order to keep the database updated.
You should just create a blank .txt file, and write anything on it, the program will take care of it.

After that you can run _**"historical_data.py"**_, the program, based on your computer power will take several hours to a day to download all the trades from KRAKEN.COM, so just keep patience, and wait, during this time the program will print the current status.

To launch the program, just open your **terminal (linux)** or your **command prompt (windows)** navigate to this program folder, and type _**"python3 historical_data.py"**_ on linux or simply _**"historical_data.py"**_ on windows.

After that open the _**"historical_data.py"**_ with any txt editor to change 1 line of the code, for further usages, get to **line 31** and add a **#** at the beginning of the line to ignore it, and cancel the **#** at the beginning of **line 32**. Like this, the second time you will use _**"historical_data.py"**_, you will not touch the big database, and you will not risk to damage it, and to restart the whole procedure from scratch losing days of work.

Once the _**"historical_data.py"**_ will finish its job, please copy the files **trades.txt**, and **last.txt**, keep them in a different folder as backup. After that you need to check for mistakes in the just created database, to do so, you should run _**"check_double_entries_historical.py"**_ ,because the file **trades.txt** contains several millions entries, it will takes several hours to check all of them for mistakes, so, once again keep patience, and wait.

Once everything is done, copy the files **trades.txt**, and "last.txt", once again, and keep them in a different folder as backup, you could delete the one you saved before as backup.
