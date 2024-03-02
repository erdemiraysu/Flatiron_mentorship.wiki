## General Tips
***
* For example, for x = [5,6,7] you would say, out loud, "a list of integers from 5 to 7 is assigned to a variable named 'x' "
* 90% of programming is googling StackOverflow.
* In coding in general and Python specifically, there are lots of ways to accomplish any given task. 
* If you get completely stuck and need to check the solutions to move forward, just look at the specific solution for the piece you got stuck on, instead of reading the solutions for the entire lab.


## What is Jupyter Notebook
* It's like a digital notebook for writing and running code, complete with text explanations and live code execution.
* Jupyter Notebook is an open-source web application that allows you to create and share documents that contain live code, equations, visualizations, and narrative text. It supports multiple programming languages, but it's most commonly used with Python.

## Google Colab set-up
* Opening a Jupyter notebook on Google Colab refers to using Google Colaboratory, often abbreviated as Colab, to access and work with Jupyter notebooks in a cloud-based environment. Google Colab, short for Google Colaboratory, is a free cloud-based service provided by Google that allows you to write and execute Python code using Jupyter notebooks directly in your web browser, without needing to install any software locally.
* When you open a Jupyter notebook on Google Colab, you're essentially uploading the notebook file (which typically has a .ipynb extension) to your Colab workspace. 
* No Setup Required: You don't need to install Python or Jupyter locally on your computer. Google Colab provides a pre-configured environment with all the necessary libraries and tools, including popular data science libraries like NumPy, Pandas, and Matplotlib.
* Free GPU and TPU: Google Colab offers free access to GPUs (Graphics Processing Units) and TPUs (Tensor Processing Units), which can be extremely useful for training deep learning models and running computationally intensive tasks.
* Cloud Storage Integration: Colab integrates with Google Drive, allowing you to easily access and save your notebook files in the cloud. 
* NEED gmail or google account
***

## Jupyter:
*Code cell, markdown cell. 
* command Z undo (control z in pc)
* # in Python is a comment and will not get executed
* Tab Completion (math.: navigate your cursor to the right of math.Press tab 
Press tab to see a list of available methods/attributes.
* Pulling up Docstrings
writing ? after the method and running the cell.

**.method() versus .method**
* Methods or attributes with Parentheses (method()): **These are functions** that are associated with an object or a class in Python. Examples include print(), append(), sort(), etc. These methods typically perform some action or computation and may or may not return a value.
* Methods or attributes without Parentheses (method): **These are attributes** of an object or a class in Python.
Examples include dtypes, shape, size, etc., in libraries like NumPy or pandas.
* Attributes:
Attributes are data associated with an object.
They represent characteristics or properties of the object.
Attributes can be accessed using dot notation (object.attribute).
* Methods:
Methods are functions associated with an object or a class.
They represent actions or behaviors that the object or class can perform.
Methods can be invoked using dot notation followed by parentheses (object.method()).


Let's continue with the analogy of the Car class to illustrate some common attributes (characteristics) and methods (actions) that might be defined for a car:

Attributes (Characteristics):

Make: The brand or manufacturer of the car (e.g., Toyota, Honda).
Model: The specific model of the car (e.g., Camry, Civic).
Color: The color of the car's exterior (e.g., blue, red).

Methods (Actions):

Drive: Start the car's engine and move the car forward.
Stop: Bring the car to a complete stop.
Accelerate: Increase the car's speed.

`# Create a list`
`my_list = [1, 2, 3, 4, 5]`

`# Accessing the length attribute`
`print(len(my_list))  # Output: 5`

`# Using the append method`
`my_list.append(6)`
`print(my_list)  # Output: [1, 2, 3, 4, 5, 6]`






Try This Out Yourself

In the cell below, navigate your cursor to the right of math.
Press tab to see a list of available methods/attributes