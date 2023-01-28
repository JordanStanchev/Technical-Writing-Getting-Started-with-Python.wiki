# Tutorial: How to Developer a Simple Calculator App Using Tkinter
## Overview

Python offers multiple options for developing a Graphical User Interface (GUI). 

One of the most commonly used methods is Tkinter. Tkinter is a standard Python interface to the Tk GUI toolkit shipped with Python. 
Python with Tkinter outputs a fast and easy way to create a GUI application. Creating a GUI using Tkinter is also a simple task.

In this tutorial, you will create a GUI-based simple calculator using the Python Tkinter module, which can perform basic arithmetic operations:
* addition, 
* subtraction, 
* multiplication, 
* and division.

As preparation for using the tutorial, you need to set up and configure Anaconda as your working environment. For more information, see xxxx.

To create the application, you will have to perform these steps:
1.	Importing the module – Tkinter.
2.	Create the main window (container) of the app.
3.	Add widgets to the main window.
4.	Apply the event Trigger on the widgets.

At the end of the tutorial, you will have a fully functional simple calculator app, with a GUI that looks like this:

![Sample GUI Interface ](https://github.com/JordanStanchev/Technical-Writing-Getting-Started-with-Python/blob/52fd47d3b4454a36288a192483b782ac099b021f/Picture1.png)

## Step 1: Importing the module – Tkinter

### Overview

In this step, you import the Tkiner modules to use to develop the calculator app. See [Tkinter Introduction](https://www.geeksforgeeks.org/python-gui-tkinter/amp/), and [lambda function](https://www.geeksforgeeks.org/python-lambda-anonymous-functions-filter-map-reduce/amp/). 

### Steps
1.	The code starts by importing the necessary modules.
2.	The tkinter module provides all the basic functionality for creating graphical user interfaces.

### Result
The Tkiner module is imported and ready for use. 

## Step 2: Create the Main Window (Container) of the App

### Overview
In this sept, create a global variable called _expression_ which will store the result of the calculation. Create 2 functions to update and evaluate the _expression_. Write driver code to initialize and manage the GUI window.

### Steps
1. Define an expression variable. Use the global keyword and assign it an empty string value ( “” ).
2. Create 2 functions to update and evaluate the expression.
2.1. The _press_ function updates the contents of the text entry box 
2.2. The _equalpress_ function evaluates the final result of the calculation.

## Step 3: Add widgets to the main window
### Overview
In this step, create a table-like structure in which the widgets will be placed. You do this by using the _grid_ method which takes three arguments: 
1. columnspan,
2. ipadx, 
3. and rowspan.

These parameters specify how many columns wide, how many rows high, and how many columns per row respectively should be used in the table layout.

Set columnspan to 4, meaning that there will be four columns in our table, iPad width divided by 2 (70), multiplied by 1 for each row in the table.

The code creates a simple calculator using the Tkinter module. 

First, the code imports everything from the Tkinter module. Next, the code creates two global variables: expression and total. The press() function is used to update the expression variable in the text entry box. The equalpress() function is used to evaluate the final expression.

Finally, the clear() function is used to clear the contents of the text entry box.

20.	Next, the driver code is created.
21.	In this code, if __name__ == “__main__”: is executed which will create a GUI window and set its background color to light green and its title to Simple Calculator.
22.	Next, the geometry() method is used to set the size of the GUI window (270
23.	The code starts with a few basic objects: a Button object, which has properties for text, font, background color, and command; and a grid object.
24.	The first three buttons (button1 through button3) each have their own individual commands associated with them.
25.	When the user clicks on one of these buttons, the corresponding command is executed.
26.	For example, when the user clicks on button1, its command is to press the number 1 key.
27.	Similarly, when the user clicks on button2’s command, it will be to press the number 2 key; and so on.
28.	Similarly, when the user clicks on button4’s command (to increase the value by 1), its grid row and column values will be set to 3 and 0 respectively.
29.	And finally when clicking on button5’s command (to decrease the value by 1), its grid row and column values will be set to 2 and 1 respectively.
30.	The code creates seven buttons, each with its own function.
31.	When the user presses one of the buttons, the corresponding command is executed.
32.	The first button, button1, has the function press(1).
33.	When clicked, this button will execute the code lambda: press(1).
34.	The second button, button2, has the function press(2), and so on.
35.	When all seven buttons have been clicked, their functions will be executed in order.