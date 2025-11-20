# Unit 3 - Data for Social Good Project

## Introduction

Software engineers develop programs to work with data and provide information to a user. Each user has different needs based on the information they are looking for from data. Your goal is to create a data analysis program for your user that stores and analyzes data to provide the information they need.

## Requirements

Use your knowledge of object-oriented programming, one-dimensional (1D) arrays, and algorithms to create your data analysis program:
- **Write a class** – Write a class to represent your user or business and store and analyze their data with no-argument and parameterized constructors.
- **Create at least two 1D arrays** – Create at least two 1D arrays to store the data that your user needs information about.
- **Write a method** – Write a method that finds or manipulates the elements in a 1D array to provide the information your user needs.
- **Implement a toString() method** – Write a toString() method that returns general information about the data (for example, number of values in the dataset).
- **Document your code** – Use comments to explain the purpose of the methods and code segments and note any preconditions and postconditions.

## User Story 

Include your User Story you analyzed for your project here. Your User Story should have the following format: 

> As an constant mukbanger influencer, <br> 
> I want to analyze the nutrition facts of common fast food places, <br> 
> so that I can easily find which food items have the highest calories.

## Dataset 

Include a hyperlink to the source of your dataset used for this project. Additionally, provide a short description of each column used from the dataset, and the data type. 

Example: 

Dataset: https://studio.code.org/data_docs/fast-food-nutrition/ 
- **Name** (String) - name of fast food item
- **Type** (String) - the category the item fits under (ex: "Burger" or "Breakfast Sandwich")
- **Vendor** (String) - the name of the vendor that produces that item
- **Calories** (int) - the number of calories per serving of that item

## UML Diagram 

Put an image of your UML Diagram here. Upload the image of your UML Diagram to your repository, then use the Markdown syntax to insert your image here. Make sure your image file name is one work, otherwise it might not properly get displayed on this README. 

![UML Diagram for unit 3 project](uml3.png) 

## Description 

Write a description of your project here. In your description, include as many vocab words from our class to explain your User Story, the chosen dataset and how your project addressed that users goals. If your project used the Scanner class for user input, explain how the user will interact with your project.

Our fast food nutrition analyzer helps a mukbang influencer find the most caloric fast-food items. Our dataset contains text files with food names, types, vendors, and calories, which we stored in 1D arrays for easy access and manipulation. 

We used methods to organize tasks such as funding the highest-calorie item for a vendor or food type, and loops with condiitonals to search the arrays and handle user input errors. 

Using the Scanner class, users can choose between two options: (1) search by vendor, or (2) search by food type. The program then returns the item with the most calories, providing insights that meet the user story's goal. 

This project demonstrates how arrays, methods, loops and file reading work together to organize data effectively. 