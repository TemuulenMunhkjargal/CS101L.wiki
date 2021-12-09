We will be experimenting with the testing module in python and using various cases.

First up is our Grades.py. We imported math so we can use math.nan and statistics to use its median module. It includes 3 functions
1. The total() function returns the sum of a list
2. The average() function returns the average of a list, except if the passed list is empty, it returns math.nan
3. The median() function returns the median of a function, except if the passed list is empty, it raises ValueError

![b1](https://github.com/TemuulenMunhkjargal/CS101L/blob/15b9d460483934bafdc3d5e74431d0bfa1e52ef9/Assignment_13/Screenshots/grades.png)

Then we have Assignment15_Grades.py, which is used to test cases for our 3 functions in Grades.py. It has 8 test cases, of which the first 5 is included in our picture here.
1. The test_total_returns_total_of_list() tests if the total() function returns the proper sum of a list.
2. The test_total_returns_0() case tests if total() returns 0 when an empty list is passed.
3. The test_average_one() function checks if average() returns the almost correct average value of a passed list.
4. The test_average_two() function is the same as before, with a different list.
5. The test_average_returns_nan() function tests if average() returns math.nan if an empty list is passed

![b2](https://github.com/TemuulenMunhkjargal/CS101L/blob/15b9d460483934bafdc3d5e74431d0bfa1e52ef9/Assignment_13/Screenshots/testgrades1.png)

We have our last 3 test cases included here
1. The test_median_one() function checks if median() returns the correct median of a list.
2. The test_median_two() function is the same, but checks a float value.
3. The test_median_raises_ValueError() function tests if median() raises a ValueError when an empty list is passed.

![b3](https://github.com/TemuulenMunhkjargal/CS101L/blob/15b9d460483934bafdc3d5e74431d0bfa1e52ef9/Assignment_13/Screenshots/testgrades2.png)

Here is the output showing all 8 cases as passed.

![f1](https://github.com/TemuulenMunhkjargal/CS101L/blob/15b9d460483934bafdc3d5e74431d0bfa1e52ef9/Assignment_13/Screenshots/output1.png)