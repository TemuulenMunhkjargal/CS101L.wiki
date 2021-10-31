We’re going to work on something that is important to all students, grade weighting.  Our program will allow the user to enter 2 types of grades; Tests and Programs.  Each of our scores is assumed to be out of 100, so we only need the users score.  The tests are 60% of a student’sgrade, while the assignments are 40%.  In order to calculate the final score, we multiply the mean score of the tests by 0.6 and add it to the mean of assignments multiplied by 0.4.When we display scores we will also show them the low, high, mean, and standard deviation of their tests and assignments.
The standard deviation is calculated by taking each value and subtracting the mean, and squaring the value.  Divide the sum of those values by the numbers of values, and take the square root of that result
When we display scores we will also show them the low, high, mean, and standard deviation of their tests and assignments.

Our program starts with its standart documentation, as well as importing math and creating global lists called Tests and Assignments.

![h](https://github.com/TemuulenMunhkjargal/CS101L/blob/17be0f38649d7463e71eb973936ffb7725b30f27/Assignment_8/Screenshots/Header.png)

This is the only function in our code score_Calc(). It doesn't take parameters and returns nothing. This picture below includes the half of the function, it checks if both lists are empty or not and assigns the variables with their correct values.

![b1](https://github.com/TemuulenMunhkjargal/CS101L/blob/17be0f38649d7463e71eb973936ffb7725b30f27/Assignment_8/Screenshots/Code1.png)

This is the end of the score_Calc() function. The reason why there's an if and else in there is because, when the lists are empty some of the variables are 'n/a' in string format. The string format {:.2f} creates an error if it is a string so I created a specific else case for that, which doesn't include the {:.2f}.

![b2](https://github.com/TemuulenMunhkjargal/CS101L/blob/17be0f38649d7463e71eb973936ffb7725b30f27/Assignment_8/Screenshots/Code2.png)

This is the first half of our main program, it runs in a while loop. It will print out the menu again everytime the loop reruns back again, and every option is in a if statement from 1-6 and q, d. The options that need it are run in an try except format with if else nested in them to catch errors.

![b3](https://github.com/TemuulenMunhkjargal/CS101L/blob/17be0f38649d7463e71eb973936ffb7725b30f27/Assignment_8/Screenshots/Code3.png)

This is the end of our program, showing what happens when you choose options 5, 6 and Q, D. But I have created two new cases that are not printed out in the initial menu as for debugging purposes. They're assigned to 7, 8 and is only used to print out the global Test and Assignment lists.

![b4](https://github.com/TemuulenMunhkjargal/CS101L/blob/17be0f38649d7463e71eb973936ffb7725b30f27/Assignment_8/Screenshots/Code4.png)

And as for output, here I first test out the values 90 and 95 in the global Tests list. And then print them out using d. It shows n/a for programs(Assignments) because it is empty currently.

![f1](https://github.com/TemuulenMunhkjargal/CS101L/blob/17be0f38649d7463e71eb973936ffb7725b30f27/Assignment_8/Screenshots/Output1.png)

Next we assign the value 100 to Assignments and then print out again to see our calculated grades and see its working. Then we continue and add 82 to Assignments again.

![f2](https://github.com/TemuulenMunhkjargal/CS101L/blob/17be0f38649d7463e71eb973936ffb7725b30f27/Assignment_8/Screenshots/Output2.png)

Continuing on we added 88, and use the debugging option to see what is in our Assignments list currently. Then we delete the score 100 from our list.

![f3](https://github.com/TemuulenMunhkjargal/CS101L/blob/17be0f38649d7463e71eb973936ffb7725b30f27/Assignment_8/Screenshots/Output3.png)

We added 70 to our Assignment list again and then display our calculated grades once again. After this I clear the Assignments list and then display my grades again as it shows n/a.

![f4](https://github.com/TemuulenMunhkjargal/CS101L/blob/17be0f38649d7463e71eb973936ffb7725b30f27/Assignment_8/Screenshots/Output4.png)

Finally at the end of our output I clear the Tests list and display my grades again to get n/a for everything as everything has been reset. Then we enter q to finally end the program.

![f5](https://github.com/TemuulenMunhkjargal/CS101L/blob/17be0f38649d7463e71eb973936ffb7725b30f27/Assignment_8/Screenshots/Output5.png)

