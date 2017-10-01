# Exercise 1 - Titanic [part 2]

```python
import pandas as pd

#read in last week's output!
df = pd.read_csv('cleaner_data.csv')

#1 - find means & modes!
m_surv = df['Survived'].mode()[0]
m_pcla = df['Pclass'].mode()[0]
m_sex = df['Sex'].mode()[0]
m_age = df['Age'].mean()
m_sib = df['SibSp'].mean()
m_parc = df['Parch'].mean()
m_fare = df['Fare'].mean()
m_emba = df['Embarked'].mode()[0]
m_deck = df['Deck'].mode()[0]


#2
#prototype average passenger:
average_joe = [892, m_surv, m_pcla, m_sex, m_age, m_sib, m_parc, m_fare, m_emba, m_deck]

#prototype average survivor Jane & average non-survivor Joe:
survivors = df[df['Survived'] == 1]
nonsurv = df[df['Survived'] == 0]

survivor_jane = [893, 1, survivors['Pclass'].mode()[0], survivors['Sex'].mode()[0],
survivors['Age'].mean(), survivors['SibSp'].mean(),
survivors['Parch'].mean(), survivors['Fare'].mean(),
survivors['Embarked'].mode()[0], survivors['Deck'].mode()[0]]

nonsurvivor_joe = [894, 0, nonsurv['Pclass'].mode()[0], nonsurv['Sex'].mode()[0],
nonsurv['Age'].mean(), nonsurv['SibSp'].mean(),
nonsurv['Parch'].mean(), nonsurv['Fare'].mean(),
nonsurv['Embarked'].mode()[0], nonsurv['Deck'].mode()[0]]
```
Some example plots follow using matplotlib:

To run the following snippets, other than the needed libraries, import the filename of the above program as data, e.g. if you save it as header.py 
```python
import header as data
```

Stacked bar for passenger count by deck:
```python
fig = plt.figure()
ax = fig.add_subplot(111)
ax.set_xlabel('Deck')
ax.set_ylabel('Passenger Count')

yellow_patch = mpatches.Patch(color='y', label='Survived')
blue_patch = mpatches.Patch(color='b', label='Not Survived')
plt.legend(handles=[yellow_patch, blue_patch])

tb = pd.pivot_table(data=data.df, values='PassengerId', index='Deck', columns='Survived', aggfunc='count')
bar1=tb[0]
bar2=tb[1]

x = np.arange(len(bar1))
firstb = plt.bar(x, bar1, 0.5, color='b')
secondb = plt.bar(x, bar2, 0.5, color='y', bottom=bar1)

plt.xticks(x, (["%d" % i for i in range(len(data.df['Deck']))]))
plt.show()
```

![](https://github.com/HY-TKTL/intro-to-data-science-2017/blob/master/stacked_bars%20-%20count-by-deck.png)

By replacing 'Deck' with any other variable of the data set, you will get a few interesting results!
Like:

![](https://github.com/HY-TKTL/intro-to-data-science-2017/blob/master/stacked_bars%20-%20count-by-sex.png)

![](https://github.com/HY-TKTL/intro-to-data-science-2017/blob/master/stacked_bars%20-%20count-by-pclass.png)

![](https://github.com/HY-TKTL/intro-to-data-science-2017/blob/master/stacked_bars%20-%20count-by-parch.png)

![](https://github.com/HY-TKTL/intro-to-data-science-2017/blob/master/stacked_bars%20-%20count-by-sibsp.png)

Scatter plot for age over fare (showing survivors/non-survivors) & comparison with the prototypes (average Joe, survivor Jane, non-survivor Joe):
```python
fig = plt.figure()
ax = fig.add_subplot(111)
ax.set_xlabel('Age')
ax.set_ylabel('Fare')

greenp = mpatches.Patch(color='g', label='Survived')
redp = mpatches.Patch(color='r', label='Not Survived')
plt.legend(handles=[greenp, redp])

plt.axvspan(76, 76, facecolor='g', alpha=1)
plt.annotate('Average Joe',xy=(data.average_joe[4],data.average_joe[7]),xytext=(105,70),
xycoords='data',textcoords='offset points',arrowprops=dict(arrowstyle="-"))

plt.annotate('Survivor Jane',xy=(data.survivor_jane[4],data.survivor_jane[7]),xytext=(105, 90),
xycoords='data',textcoords='offset points',arrowprops=dict(arrowstyle="-"))

plt.annotate('Non-Survivor Joe',xy=(data.nonsurvivor_joe[4],data.nonsurvivor_joe[7]),xytext=(100,50),
xycoords='data',textcoords='offset points',arrowprops=dict(arrowstyle="-"))

plt.scatter(data.survivors['Age'], data.survivors['Fare'], s=10, marker='o', c='g', lw=0, alpha=0.7)
plt.scatter(data.nonsurv['Age'], data.nonsurv['Fare'], s=10, marker='o', c='r', lw=0, alpha=0.7)
plt.scatter(data.average_joe[4], data.average_joe[7], s=60, marker='o', c='k', lw=0)
plt.scatter(data.survivor_jane[4], data.survivor_jane[7], s=60, marker='o', c='m', lw=0)
plt.scatter(data.nonsurvivor_joe[4], data.nonsurvivor_joe[7], s=60, marker='o', c='b',  lw=0)

plt.show()
```

![](https://github.com/HY-TKTL/intro-to-data-science-2017/blob/master/scatter_plot%20-%20fare-by-age.png)

Noticed anything strange? [7]
The process we followed last week to 'clean up' the data, by imputing all missing values with the mean/mode of each column, has a very obvious effect on our data. In the stacked bar graphs, you can see the average value/factor gathering an extreme amount of passengers, compared to the rest of the factors. And in the scatter plot, the density of non-survivors at the age of 30 represents the same.

What if we take away all the rows that contain N/A values?
That would probably make our visualizations less extreme. But how impartial would then again our data be? Especially in a small data set like this, is it worth the loss of useful information (from the rest of the columns), just to get rid of (maybe even) one missing value of that row?

# Exercise 2

Check [here](https://github.com/HY-TKTL/intro-to-data-science-2017/blob/master/Exercise%2B2.ipynb) for Jupyter notebook / markdown 


# Exercise 4 - GIS

The task is very simple using Geopandas.

```
import geopandas as gpd

%matplotlib inline     # this is for Jupyter notebooks, remove if not using

world_m = gpd.read_file('world_m.shp')
cities = gpd.read_file('cities.shp')
base = world_m.plot();
cities.plot(ax=base, marker='o', color='red', markersize=5);

# the above plots all cities in the Gulf of Guinea because the world_m data is in 
# Mercator projection ("WGS_84_World_Mercator" in world_m.prj) and the cities are 
# in "GCS_WGS_1984" (see cities.prj)

# let's convert cities to Mercator (epsg=3395); see http://spatialreference.org/

cities_mercator = cities.to_crs(epsg=3395)

cities_mercator.plot(ax=base, marker='o', color='orange', markersize=5);
# this time the cities (orange) are in the right places!
```

![](https://github.com/HY-TKTL/intro-to-data-science-2017/blob/master/pasted_image_at_2017_09_18_03_02_pm.png)

The red dot shows all the cities in the Gulf of Guinea whereas the orange dots are
the correct locations.