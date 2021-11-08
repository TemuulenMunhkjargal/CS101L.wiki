We are reading in crime data from a csv file, and our program will need to process various forms of data from the file. We will need the amount of crimes comitted in months, zip codes and the crime with the highest # of offenses.

Our header starts with the standart documentation, including the algorithm, error handling and problem of the code with basic contact information. The library csv is imported here and also a dict variable named MONTHS with keys as 1-12 months and its value as the corresponding month in string format.

![h1](https://github.com/TemuulenMunhkjargal/CS101L/blob/871615c2965fb61a82174aea2a4bda6ae287ea17/Assignment_9/Screenshots/Header.png)

Continuing on the functions readInFile(str), monthFromNumber(int) and createReportedDateDict(lst) are created here. In the screenshot each function has its docstring explaining what it returns.

![b1](https://github.com/TemuulenMunhkjargal/CS101L/blob/871615c2965fb61a82174aea2a4bda6ae287ea17/Assignment_9/Screenshots/b1.png)

The 4 functions here also have the appropriate docstring shown explaining what they return like the last ones.

![b2](https://github.com/TemuulenMunhkjargal/CS101L/blob/871615c2965fb61a82174aea2a4bda6ae287ea17/Assignment_9/Screenshots/b2.png)

This is the main part of our program, as it first starts out calling the function to read from the csv file. After that the data of the csv file is put into a list with nested lists inside it. Each nested list contains a row of the csv file. After that the CreateReportedMonthDict(lst) function is called to get the months with how many times offenses were committed in that month. Then the getTopTenValues(dict) function is called to get the month with the most # of crimes. Then createOffenseDict(lst) is called with getTopTenValues(dict). The process is the exact same with a few index differences as it gathers the offense that was committed the highest amount of times. Finally the createOffenseByZip(lst) function is called to find how much crimes were comitted in a certain zip code.

![b3](https://github.com/TemuulenMunhkjargal/CS101L/blob/871615c2965fb61a82174aea2a4bda6ae287ea17/Assignment_9/Screenshots/b3.png)

The output shows the month with the highest # of crimes, the offense that occured the most, and shows how much a crime that was inputted in by the user was committed by zip codes.

![f](https://github.com/TemuulenMunhkjargal/CS101L/blob/871615c2965fb61a82174aea2a4bda6ae287ea17/Assignment_9/Screenshots/output.png)