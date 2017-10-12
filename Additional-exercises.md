These exercises are for you to fill in for exercises that you may have missed. They are completely voluntary. You may choose to do any number (0-3) of them, and they will be added to you exercise points.

These exercises can be returned at the remaining exercises sessions which will be otherwise used for Q&A about the miniprojects. You should make a **small report** about your additional exercise solutions which you can then print out and give to the TA to collect the points. 

**The additional exercises can also be submitted by email to your exercise group TA. The strict deadline (either by paper or by email) is Thursday October 19, at 4.15pm.**

You can get 4.5 exercise points (which will make 50% of your grade) in total: each of the four first weeks makes up one point, and week 5 (where there is only the GDPR exercise) will make 0.5 points. You get fractional points for each individual exercise. For example, on week 1 we had three exercises, so each of them gives you 0.333 points; on week 2 we had four exercises, so each of them gives you 0.25 points, etc.

The following additional exercises are each worth 0.5 points, so you can get max 1.5 exercise points on top of the points that you got from the regular exercises (max 4.5). The total maximum will be 4.5 in any case, so if you have completed all the regular exercises, these points will not add anything towards the grade -- in that case, you'd probably better focus on the miniproject instead.

# Additional Exercise 1 - GoT

Download the [Game of Thrones](https://www.kaggle.com/mylesoneill/game-of-thrones) dataset from Kaggle. Your task is to analyse the characteristics of different characters by splitting the data into two parts according to whether the character is alive or not (column `isAlive` in table `character-predictions`). (Recall the Titanic exercise.)

1. First choose a subset of more than five but less than ten potentially interesting columns in the data and discard the rest. Choose columns that have some missing data but still enough entries that they can are potentially interesting and useful. **Your columns should include at least: `title`, `culture`, `House`, and `age`.**

2. Impute values for the missing entries following the instructions in the Titanic exercise.

3. Produce prototype or typical living and dead characters. Do such prototype cases exist in the data? 

4. Describe them using various summary statistics and graphical displays.

5. Repeat the same but instead of imputation, remove all records where at least one entry is missing. Compare the results. Which one do you think is a safer approach to handle missing data. Why?


# Additional Exercise 2 - GIS

Using a GIS package, produce visualizations of some geographic data. Examples of nice geographic datasets include: [Crimes in Chicago](https://www.kaggle.com/currie32/crimes-in-chicago), [Pleiades](https://pleiades.stoa.org/downloads), [World Countries](https://github.com/mledoze/countries).

1. In case of plain geographic data (such as the World Countries dataset), you should combine it with some additional data (such as CO2 emissions per country; it's your task to find such data somewhere) to obtain some interesting content to visualize.

2. Produce various maps to visualize an interesting point in the data. That is, do not simply draw maps with some data, but try to find a surprising phenomenon in the data. Even better if you can dig deeper to find an explanation that explains the at-first-surprising phenomenon.


# Additional Exercise 3 - Linear regression with feature selection

Download the [TED Talks](https://www.kaggle.com/rounakbanik/ted-talks) dataset from Kaggle. Your task is to predict both the ratings and the number of views of a given TED talk. You should focus only on the `ted_main` table.

1. Having downloaded the data, extract the following ratings from column `ratings`: `Funny`, `Confusing`, `Inspiring`. Store these values into respective columns so that they are easier to access.

2. Extract the tags from column `tags`. Count the number of occurrences of each tag and select the top-100 most common tags. Create a binary variable for each of these and include them in your data table, so that you can directly see whether a given tag (among the top-100 tags) is used in a given TED talk or not.

3. Construct a linear regression model to predict the number of views based on the data in the `ted_main` table, including the binary variables for the top-100 tags that you just created. You can ignore the speaker name and other non-structured data.

4. Do the same for the Funny, Confusing, and Inspiring ratings.

5. You will probably notice that most of the tags are not useful in predicting the views and the ratings. You should use some kind of variable selection to prune the set of tags that are included in the model. You can use for example classical p-values or more modern [Lasso](https://en.wikipedia.org/wiki/Lasso_(statistics)) techniques. Which tags are the best predictors of each of the response variables?

6. Produce summaries of your results. Could you recommend good tags -- or tags to avoid! -- for speakers targeting plenty of views and/or certain ratings?