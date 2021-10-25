In this lab we’ll write a program to read through a file containing information about fuel economy and output the results to a file above a threshold that the user gives. If the user wants to see all vehicles with a combined mpg greater than 50, then your program will output that information to the file of their choosing.

This is the header of the program containing documentation about the algorithm, error handling and the general problem

![header](https://github.com/TemuulenMunhkjargal/CS101L/blob/c3b440ca8d9cf181cb5a49b328616d3d3ad2d058/Assignment_7/Screenshots/Header.png)

Here the program starts with importing exists from os.path to for checking if the files entered exist.
The functions get_MPG() and get_InputFile() are created here. 
* get_MPG takes no parameters and returns a single float value
* get_InputFile() returns the file name to read from as a string 

![code1](https://github.com/TemuulenMunhkjargal/CS101L/blob/c3b440ca8d9cf181cb5a49b328616d3d3ad2d058/Assignment_7/Screenshots/Code1.png)

get_OutputFile() is created and is the exact same as get_InputFile() mentioned before

![code2](https://github.com/TemuulenMunhkjargal/CS101L/blob/c3b440ca8d9cf181cb5a49b328616d3d3ad2d058/Assignment_7/Screenshots/Code2.png)

The function readInput(str, int) is the main driving force of our program.
1. It first reads the file and stores it in the list 'data'
2. Then the list is processed using strip() and split('\t'), and saved into a new list called 'processedData', it contains nested lists inside it.
3. The user mpg that was entered before is used and is checked if its higher than every cars combinedmpg, which is at the index [iter][7].
4. If the combinedmg at index [iter][7] is a value not convertible to float, it will be saved into a new list ErrorValue[] and other information of the 
   car will be saved to another list called ErrorCar[]
5. Finally if there were errors located they're appended to a list called Errors[]
6. The cars that had higher mpg than user input will have their info saved to a list called finalList[]
7. finalList[] and Errors[] are returned

![code3](https://github.com/TemuulenMunhkjargal/CS101L/blob/c3b440ca8d9cf181cb5a49b328616d3d3ad2d058/Assignment_7/Screenshots/Code3.png)

The end of our program includes the main program that calls the functions mentioned before. With the two returned lists from readInput it iterates over them and writes it to the output file from user input. If errors occured they're displayed in the terminal and not written to the file.

![code4](https://github.com/TemuulenMunhkjargal/CS101L/blob/c3b440ca8d9cf181cb5a49b328616d3d3ad2d058/Assignment_7/Screenshots/Code4.png)

Picture of program output including checking for input errors

![Output](https://github.com/TemuulenMunhkjargal/CS101L/blob/c3b440ca8d9cf181cb5a49b328616d3d3ad2d058/Assignment_7/Screenshots/Output.png)