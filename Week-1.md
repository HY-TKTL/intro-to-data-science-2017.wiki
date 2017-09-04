# Exercise 1 - Titanic

You can download the Titanic dataset from TODO. It is interesting because TODO ... 

1. Read the data in your favorite language. Hint: with Python use can use `pandas`

2. Have a look at the data. We will build new representations of the dataset that are better suited for a particular purpose. Some of the columns, e.g "name", simply identify a person and cannot be useful for prediction tasks - remove them. 

3. The column "Cabin" contains a letter and a number. A clever data scientist might conclude that the letter stands for a deck on the ship (which is indeed true) and that having just the deck information might improve the results of a classifier predicting an output variable. Add a new column to the dataset, which is simply the deck letter. 

4. You'll notice that some of the columns, such as the previously added deck number are [categorical](https://en.wikipedia.org/wiki/Categorical_variable). Their representation as a string is not efficient for further computation. Transform them into numeric values, such that an integer id corresponds to each unique category. Hint. `pandas` can do this for you.

5. Some of the rows in the data have missing values, e.g when the cabin number of a person is not known. Most machine learning algorithms have trouble with missing values, and they need to be handled in preprocessing:

    a) For continous values, replace the missing values with the average of the non-missing values of that column. 
    
    b) For discrete and categorical values, replace the missing values with the median of the column.

    This is known as [imputation](https://en.wikipedia.org/wiki/Imputation_(statistics)).

6. At this point every value in our dataset should be a number. Write the data, with the modifications, to a `.csv` file. Then, write another file, this time in the  `json` format, with following structure:

```
[
    {
        "Deck": 0,
        "Age": 20,
        "Survived", 0
        ...
    },
    {
        ...
    }
]

```