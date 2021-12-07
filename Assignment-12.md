In this assignment we imported the turtle module in python and used it to draw various shapes.

First up is the header of our program with documentation, including basic information and the algorithm, although a bit barebones.

![h1](https://github.com/TemuulenMunhkjargal/CS101L/blob/f0c56294dfb435b63f5fc903bd5a284521cacee6/Assignment_12/Screenshots/h1.png)

The superclass Pointer is shown here, it has its __init__ method, along with draw and draw_action. The draw action will be always called to first initialize and start the drawing process, hence this being a superclass. The Box class is created below it, inheriting from the Point class. It's __init__ has an extra parameter of width and height. The draw_action method of the Box class is created, which draws a box based on the given width and height.

![b1](https://github.com/TemuulenMunhkjargal/CS101L/blob/f0c56294dfb435b63f5fc903bd5a284521cacee6/Assignment_12/Screenshots/b1.png)

The class BoxFilled is created here. It inherits from the Box class and its __init__ has an extra parameter called fillcolor. The draw_action method of this class begins filling in its color and calls its parent classes functions draw_action method to draw the initial box shape. The Circle class is shown next, inheriting from Pointer. It's method is the same as Box and BoxFilled. Both the classes Circle and FillCircle work together just like how Box and BoxFilled work together. Then on the very bottom end of our code, we initialized the classes and called the draw method, which goes back to the superclass method.

![b2](https://github.com/TemuulenMunhkjargal/CS101L/blob/f0c56294dfb435b63f5fc903bd5a284521cacee6/Assignment_12/Screenshots/h2.png)

The result here is shown below

![f1](https://github.com/TemuulenMunhkjargal/CS101L/blob/f0c56294dfb435b63f5fc903bd5a284521cacee6/Assignment_12/Screenshots/output.png)



