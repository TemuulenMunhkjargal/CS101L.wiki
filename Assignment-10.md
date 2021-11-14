In this Exam you will ask the user for a text file to read.  You’ll want to read all the words and output a count of the words that are used the most.  ( We’ll only be concerned with words that have a length greater than 3 ) 

Here is the start of the code with documentation. We imported collections to make handling dictionaries easier and initialize the global dictionary wordDict. We also initialized a string called 'characters' that includes all the special characters, which will be used later.

![h1](https://github.com/TemuulenMunhkjargal/CS101L/blob/ea48a2e93cf95c3f79c8b48293e00803ea1d60ec/Assignment_10/Screenshots/h1.png)

The function PrintDict() is called here and it takes a list as its parameter. The docstring is included in the function as you can see.

![b1](https://github.com/TemuulenMunhkjargal/CS101L/blob/ea48a2e93cf95c3f79c8b48293e00803ea1d60ec/Assignment_10/Screenshots/b1.png)

The function MainProcessing() with no parameters is defined here, with it's docstring. It has some error handling and a portion of the process documented in the middle. Below we can see the our main code which calls MainProcessing(). Then passes the returned list to PrintDict.

![b2](https://github.com/TemuulenMunhkjargal/CS101L/blob/ea48a2e93cf95c3f79c8b48293e00803ea1d60ec/Assignment_10/Screenshots/b2.png)

Below are 2 pictures of the output reading from 2 different files. A case of the error handling is also shown (invalid filename).

![f1](https://github.com/TemuulenMunhkjargal/CS101L/blob/ea48a2e93cf95c3f79c8b48293e00803ea1d60ec/Assignment_10/Screenshots/f1.png)
![f2](https://github.com/TemuulenMunhkjargal/CS101L/blob/ea48a2e93cf95c3f79c8b48293e00803ea1d60ec/Assignment_10/Screenshots/f2.png)