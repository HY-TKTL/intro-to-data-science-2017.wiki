# Exercise 1 Titanic

```
    import json
    import numpy as np
    import pandas as pd
    import matplotlib.pyplot as plt

data = pd.read_csv("test.csv")

categorical_values = ["Sex", "Embarked", "Cabin"]
values_to_remove = ["Ticket", "Name"]

# Turn categorical values into numbers instead of strings
for val in categorical_values:
    data[val] = data[val].astype('category')

cat_columns = data.select_dtypes(['category']).columns
data[cat_columns] = data[cat_columns].apply(lambda x: x.cat.codes)

# Remove useless columns
for val in values_to_remove:
    del data[val]

# Imputation
data.replace(-1, np.NaN, inplace=True)

for val in categorical_values:
    data[val].fillna(data[val].median(), inplace=True)

# Continuous features
for val in ["Age", "Fare", "Pclass", "SibSp"]:
    data[val].fillna(data[val].mean(), inplace=True)

with open("out.json", 'w') as f:
    f.write(data.to_json(orient="records"));
```