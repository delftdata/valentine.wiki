### Introduction

This is a guide on how to add new algorithms to the framework.

#### Where
* Create a new branch from the [experiments-framework branch](https://github.com/tud-delta/schema-matching-benchmark/tree/experiments-framework). 
* Add your implementation inside the [algorithms](https://github.com/tud-delta/schema-matching-benchmark/tree/experiments-framework/algorithms) folder. 
* The main class of your algorithm must extend the [BaseMatcher class](https://github.com/tud-delta/schema-matching-benchmark/blob/experiments-framework/algorithms/base_matcher.py). 
* Implement the get_matches method that returns a dictionary entry with a tuple as a key that looks like this (column1, column2) and a value that is a **similarity** metric between the two columns. 
* Import the class that you extended inside the [algorithms.py](https://github.com/tud-delta/schema-matching-benchmark/blob/experiments-framework/algorithms/algorithms.py) script so that it is visible to the framework.


**Important:** Make sure that the column names contain the table name as well e.g. column1 = table_name + "__" + column_name. This is needed because two columns might have the same name in two different tables.

**Important:** We need a similarity metric because we sort the results in descending order. If you have a distance metric use the following formula to convert it to a similarity metric 1/(1+D).  


