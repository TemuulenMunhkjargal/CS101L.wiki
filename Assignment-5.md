### **Check Digit**
A check digit is a digit that is used in a string or value that determines if the rest of the value is correct.  A formula applied to the rest of the values is applied and the value is compared against the check digit, if they are equal, then the number was likely valid.  If they are not,then a character may have been entered incorrectly.Check digits are used in ISBN library book numbers, VIN numbers on your car, Credit Card Numbers and almost any place where data entry errors are likely to happen and must be avoided.You will want to use functions to break the program down as much as possible into smaller tasks.  While you are testing you may also want to show code word so that it is easier to test.We’ve again given you a set of unit tests to pass.  We have not defined the functions in the solution, but will give you the function signatures that are required.  You may add extra functions.You should be able to iterate over strings by index, get a value in a string by index.  You also need to be able to convert a string value to a number.  All characters in a computer have a number associated with them.  For instance, the string character A has a value of 65, while a lower case a has a value of 97.  You can, get the integer value of a string character with the ord function.  You can convert it back with the chr function as shown below.Notice in the sample below, we can get the value of A, then we get the value of a, then we get the character associated with the integer 66.  The last part, gets the integer value of the character for the upper case A, we add 1 to it, convert it back to a character with chr and then output the result.  The character that is one higher than A which is B.

**Here is the start of the program with my documentation with written contact info, problem description, algorithm process and special error handling**

![Documentation](https://github.com/TemuulenMunhkjargal/CS101L/blob/559252e5b5e1380747db69b3d2fdfc6c2852ac91/Assignment_5/Screenshots/Documentation.png)

**Starting the program with import string, the functions character_value(str) and get_check_digit(str) are created here.**

![Code1](https://github.com/TemuulenMunhkjargal/CS101L/blob/559252e5b5e1380747db69b3d2fdfc6c2852ac91/Assignment_5/Screenshots/Source-Code1.png)

**Next verify_check_digits(str) function is initialized and handles most of the programs errors.**

![Code2](https://github.com/TemuulenMunhkjargal/CS101L/blob/559252e5b5e1380747db69b3d2fdfc6c2852ac91/Assignment_5/Screenshots/Source-Code2.png)

**The functions get_school(str) and get_grade(str) are created here. They are called later in the main body when verify_check_digit(str) returns true**

![Code3](https://github.com/TemuulenMunhkjargal/CS101L/blob/559252e5b5e1380747db69b3d2fdfc6c2852ac91/Assignment_5/Screenshots/Source-Code3.png)

**The main body of the program**

![Code4](https://github.com/TemuulenMunhkjargal/CS101L/blob/559252e5b5e1380747db69b3d2fdfc6c2852ac91/Assignment_5/Screenshots/Source-Code4.png)

**Output of the program showing every error handling type and correct ouput**

![Output](https://github.com/TemuulenMunhkjargal/CS101L/blob/4927976f4209c4d9cda0a1e0de61fb4a1795eb74/Assignment_5/Screenshots/Output.png)