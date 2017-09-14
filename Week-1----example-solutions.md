# Exercise 1 - Titanic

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

# Exercise 2 - Text data

```
import json
import string

# Read json objects into an array
data = []
with open("Automotive_5.json") as f:
    for line in f:
        data.append(json.loads(line))

# Lowercasing, remove punctuation
for entry in data:
    edited = entry["reviewText"]
    edited = "".join(l for l in edited if l not in string.punctuation)
    edited = edited.lower()
    entry["reviewText"] = edited

# Remove stopwords
with open("stop-word-list.csv") as f:
    stopwords = set(f.read().split(", "))
    
for entry in data:
    text = entry["reviewText"]
    entry["reviewText"] = " ".join([word for word in text.split() if word not in stopwords])

# Apply stemming
from nltk.stem.porter import *
ps = PorterStemmer()
for entry in data:
    entry["reviewText"] = " ".join([ps.stem(word) for word in entry["reviewText"].split()])

# Split into positive and negative
pos = []
neg = []

for entry in data:
    if entry["overall"] > 3:
        pos.append(entry["reviewText"])
    elif entry["overall"] < 3:
        neg.append(entry["reviewText"])

with open("pos.txt", 'w') as f:
    f.write("\n".join(pos))
with open("neg.txt", 'w') as f:
    f.write("\n".join(neg))
```