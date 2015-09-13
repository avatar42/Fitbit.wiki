Loops through your food diary pages and saves the rows to a CSV file named MyFitnessPalFood.csv

Do a Maven install to create the jar or download the jar

From the jar directory run 
**java -cp [FitbitReader.jar](https://github.com/avatar42/Fitbit/blob/master/target/FitbitReader.jar?raw=true) dea.myFitnessPal.MyFitnessPalFoodExport userName password oldestDate [newestDate]**

Example:**java -cp [FitbitReader.jar](https://github.com/avatar42/Fitbit/blob/master/target/FitbitReader.jar?raw=true) dea.myFitnessPal.MyFitnessPalFoodExport bob1980 P@$$w0rd 7/10/2015 7/30/2015**

Would get all of bob1980's food logs from 7/10/2015 to 7/29/2015

If 7/30/2015 had been left off it would get up to today

Creates the CSV file in the current directory