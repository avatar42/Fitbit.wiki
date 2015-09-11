A quick and dirty program for getting your data down loaded before the Aug 27th shutdown of custom trackers and journals

[See Old-manual-logging-pages-will-be-retired-on-8-31](https://community.fitbit.com/t5/Fitbit-com-Dashboard/Old-manual-logging-pages-will-be-retired-on-8-31/td-p/894230)

Update Fitbit has extended the deadline to Monday Aug 31th.
I've stuck a jar file at https://drive.google.com/open?id=0B0zp3DlgiRDQNXlNX1VnMG9YZFE for a those non programmers still struggling to get their data off Fitbit before Monday. Once Fitbit removes journals I'll be deleting the jar

To run the program

edit the line below replacing:
YOUR_LOGIN with your login (email)
YOUR_PASSOWRD with your fitbit password
DATE_OF_FIRST_JOURNAL with date of oldest journal entry.
as in java -jar target/FitbitReader.jar bob@gmail.com P@$$w0rd 8/31/2013

java -jar target/FitbitReader.jar YOUR_LOGIN YOUR_PASSOWRD DATE_OF_FIRST_JOURNAL

**Update 9/2/2015 Fitbit removed the tab but the URL is still there so you can still get your data if you hurry.**

**Update 9/11/2015 Fitbit has removed the URL now so you have missed your chance to get your data. Fitbit says there will be an export tool at some point (see post link above) but since they have known about this change for over a year I would not hold my breath.**