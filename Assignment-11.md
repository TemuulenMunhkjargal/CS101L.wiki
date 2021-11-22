We’ll use our skills to create a clock class that can keeptrack of hours, minutes and seconds.   The you should be able to create an instance with values for hour, minutes and seconds.  You’ll want to make a new class with a __ini__ method.  You’ll want to set the attributes for hour, minute, and second in the init.

The header of the code starting with documentation, importing the time library and initiliazing our Clock class with its __init__. The hour, minute and seconds have a default parameter of 0 and clockType is default to 0. If the clockType is 1 the time format will change from 24 hour to 12 hour (which uses am and pm). I have also included some basic logic to increment the hour and minute if they are above 60.

![h1](https://github.com/TemuulenMunhkjargal/CS101L/blob/2d245313d30c2a0d555607adc21b118240289afc/Assignment_11/Screenshots/header.png)

The code for the Clock class continues in this picture. The method tick() is introduced here which increments the second. It has the same logic from __init__ to increment the hour and minute also. The __str__ returns the time in a formatted manner. And depending on the clockType which was established before, it returns it in either the 24 or 12 hour format. The hour for the 12 hour format is always calculated off the 24 hour base self.hour so the true value of self.hour is never changed.

![b1](https://github.com/TemuulenMunhkjargal/CS101L/blob/2d245313d30c2a0d555607adc21b118240289afc/Assignment_11/Screenshots/b1.png)

The clock class has ended and in this section of the code is only the main part of the code. We can see the user inputs for the hour, minute and second here. We initiliaze the Clock class with clock and clock1 but with different values for the clockType. Since the default value for clockType is 0 clock is already defaulted to the 24 hour format, but clock1 passes the value 1 to clockType so clock1 will have the 12 hour format. Then we ask the user how many seconds he wants to run the tick() method and print the results. We use the previously imported time library to use the sleep function which pauses our print for 1 second.

![b2](https://github.com/TemuulenMunhkjargal/CS101L/blob/2d245313d30c2a0d555607adc21b118240289afc/Assignment_11/Screenshots/b2.png)

For the output, we gave both clock and clock1 the same parameters. Hour = 23, Minute = 59, Second = 55. And then we make it run for 7 seconds which will call the tick() function 7 times. Notice how both times change, from 23 to 0 and the pm changes to am since it just passed midnight.

![f1](https://github.com/TemuulenMunhkjargal/CS101L/blob/84588ef52a5c89023ea7177c511a5122805addcb/Assignment_11/Screenshots/output.png)
