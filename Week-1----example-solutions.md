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

# Exercise 3 - SQL (Baseball)

The solution uses SQL only.

```
# exercise 1.3.3: Join together the tables player and hall_of_fame by
#  the key player_id which appears in both. Select the rows where the
#  field inducted takes value 'Y' (i.e., those entries where the
#  player in question was voted to the Hall of Fame). You should get
#  312 famous players, including Babe Ruth and Yogi Berra.

select name_first, name_last, yearid
from player
inner join hall_of_fame
on player.player_id = hall_of_fame.player_id
where hall_of_fame.inducted = 'Y'
;

# outputs 312 player names, starting with 
# Ty|Cobb|1936
# Babe|Ruth|1936
# Honus|Wagner|1936


# Exercise 1.3.4: Now join in a third table, player_college, again by
#  the key player_id. The layer_college table indicates for which
#  college (university) the player has played, if any, in each
#  year. Note that the number of rows in the table player_college per
#  player varies between zero and nine (somebody probably enjoyed
#  studying as much as y ou do!).  
#
#  Keep the restriction that the player should have been selected to
#  the Hall of Fame (inducted = 'Y'), and group the output by college
#  (college_id). Count how many Hall of Fame players are alumni of
#  each college. There is one college that has as many as three. Which
#  one? (To see the full name of the college, you can look up the
#  college_id in table college.)

select player.player_id, name_first, name_last, college_id
from player
inner join hall_of_fame
on player.player_id = hall_of_fame.player_id
inner join player_college
on player.player_id = player_college.player_id
where hall_of_fame.inducted = 'Y'
group by player.player_id, college_id
order by college_id
;

# outputs 66 player-college pairs, ordered by college, starting with
# seweljo01|Joe|Sewell|alabama
# jacksre01|Reggie|Jackson|arizonast
# thomafr04|Frank|Thomas|auburn
# lyonste01|Ted|Lyons|baylor

select college_id, count(distinct player.player_id) c
from player
inner join hall_of_fame
on player.player_id = hall_of_fame.player_id
inner join player_college
on player.player_id = player_college.player_id
where hall_of_fame.inducted = 'Y'
group by college_id
order by c desc
;

# outputs 57 lines with college_id, no. of HoF players (having at least 1 of them)
# starting with
# usc|3
# cincy|2
# columbia|2
# flmdnjc|2
```

So the answer to the question which college has most HoF alumni is University of Southern California (USC).