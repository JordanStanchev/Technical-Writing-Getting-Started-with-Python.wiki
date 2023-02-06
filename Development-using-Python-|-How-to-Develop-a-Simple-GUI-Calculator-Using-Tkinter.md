# Tutorial: How to Develope a Simple Calculator App Using Tkinter
## Overview

Python offers multiple options for developing a Graphical User Interface (GUI). 

One of the most commonly used methods is Tkinter. Tkinter is a standard Python interface to the Tk GUI toolkit shipped with Python. 
Python with Tkinter outputs a fast and easy way to create a GUI application. Creating a GUI using Tkinter is also a simple task.

In this tutorial, you will create a GUI-based simple calculator using the Python Tkinter module, which can perform basic arithmetic operations:
* addition, 
* subtraction, 
* multiplication, 
* and division.

As preparation for using the tutorial, you need to set up Jupyter as your working environment. For more information, see (https://jupyter.org/install).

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
1.	The code starts by importing everything from the Tkinter module. Code used is "from tkinter import * "
2.	The tkinter module provides all the basic functionality for creating graphical user interfaces. 

### Result
The Tkiner module is imported and ready for use. 

## Step 2: Create the Main Window (Container) of the App

### Overview
In this sept, create a global variable called _expression_ which will store the result of the calculation. Create two functions named "press" and "equalpress" to update and evaluate the _expression_. Write "clear" function to clear the contents of the text box. Write driver code to initialize and manage the GUI window. 

### Steps
1. Define an expression variable. Use the global keyword and assign it an empty string value ( “” ).
2. Create two functions to update and evaluate the expression.
2.1. The _press_ function is used to update the contents of the text entry box with the help of "set" function. 
2.2. The _equalpress_ function evaluates the final result of the calculation. It has used "try" method to catch exceptions like division errors and handlining with zero.
3. The clear() function is used to clear the contents of the text entry box.
4. Driver code is created.
"if __name__ == "__main__":
    ####  create a GUI window
    gui = Tk()
 
    ####  set the background colour of GUI window
    gui.configure(background="light green")
 
    ####  set the title of GUI window
    gui.title("Simple Calculator")"
In this code, if __name__ == “__main__”: is executed it will create a GUI window and set its background color to light green and its title to "Simple Calculator".

The geometry() method is used to set the size of the GUI window:
" # set the configuration of GUI window
    gui.geometry("270x150")"
### Result
The main window (container of the application) is created and ready for use. 


## Step 3: Add widgets to the main window
### Overview
In this step, create a table-like structure in which the widgets will be placed. You do this by using the _grid_ method which takes three arguments: 
1. columnspan,
2. ipadx, 
3. and rowspan.

These parameters specify how many columns wide, how many rows high, and how many columns per row respectively should be used in the table layout.

### Steps
1. Button object are created which has properties for text, font, background color, and command; and a grid object. A separate button is created to shown numbers from 0 to 9 along with calculation buttons for addition, subtraction, multiplication, and division operation. Moreover, equal, clear, and decimal buttons are also created to complete the widgets of the calculator.
2. Set columnspan to 4, meaning that there will be four columns in our table, with a height of 1 and width of 7 and red background color. 

### Result
All widgets are created and ready to use in our application. 

## Step 4: Apply event Trigger to the widgets
### Overview
In this step, the user triggers any event by clicking any button on the calculator.

### Steps
 The corresponding command is executed when the user clicks on one of these buttons.
1. The first button, button1, has the function press(1). When clicked, this button will execute the code lambda: press(1).
2. The second button, button2, has the function press(2), and so on.
3. When all seven buttons have been clicked, their functions will be executed in order.

### Result
Our application is in use by the user and the calculator is working to add, subtract, multiply, and divide any value. 
