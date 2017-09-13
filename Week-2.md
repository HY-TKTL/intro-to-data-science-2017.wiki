Exercise 1

In this exercise, we'll continue to study the Titanic data set which was used in Exercise 1.1. Now that we have preprocessed it a bit, it's time to do some exploratory data analysis.

1. First consider each feature variable in turn. For categorical variables, find out the most frequent value, i.e., the 
  mode. For numerical variables, calculate the median value.

2. Combining the modes of the categorical variables, and the medians of the numerical variables, construct an imaginary 
  "average Joe" on board of the ship. Also following the same procedure for using subsets of the passengers, construct the 
  "average survivor Jane" and the "average non-survivor Joe".

3. Now study the distributions of the variables in the two groups. How well do the average cases represent the respective 
  groups? Can you find actual passengers that are very similar to the representative of their own group (survivor/non-
  survivor)? Can you find passengers that are very similar to the representative of the other group?

4. To give a more complete picture of the two groups, provide graphical displays of the distribution of the variables in 
  each group whenever appropriate (not, e.g., on the ticket number).

5. One step further is the analysis of pairwise and multivariate relationships between the variables in the two groups. Try 
  to visualize two variables at a time using, e.g., scatter plots and use a different color to display the survival status. 
  Hint: to better show many data points with the same value for a given variable, you can use either transparency of 
  'jitter'.

6. Try to come up with visualizations that best brings forth the differences between the two groups of passengers.

7. Finally, recall the preprocessing that was carried out in last week's exercises. Can you say something about the effect 
  of the choices that were made, in particular, to use the mode or the mean to impute missing values, instead of, for 
  example, ignoring passengers with missing data?