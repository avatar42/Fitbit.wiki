So far just a straight convert to one reading per row similar to the FitBit export without the summing.

1. Edit /FitbitReader/src/main/resources/myNetDiary.properties
   Change the trackers line to include just the trackers you wish to export and the tags line for the tags you want to track (currently only one per record)
2. Do a Maven install to create the jar
3. Download the [Day Parts Report](http://www.mynetdiary.com/dayPartsReport.do) as Excel sheet by clicking  Export to Excel spreadsheet
4. From the project directory run
   java -cp target\FitbitReader.jar dea.mynetdiary.XlstoCSV pathToSheet
   Will create pathToSheet.csv