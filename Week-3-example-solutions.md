# Exercise 2 - HASYv2 Logistic Regressor & Majority Classifier comparison
```python
import numpy as np
import scipy.misc
import pandas as pd
import matplotlib.pyplot as plt
from sklearn.model_selection import train_test_split
from sklearn.multiclass import OneVsRestClassifier
from sklearn.linear_model import LogisticRegression
from sklearn.dummy import DummyClassifier
from sklearn.metrics import accuracy_score

```
1. Cleaning & reforming our data
```python
df = pd.read_csv('hasy-data-labels.csv')
df = df[df.symbol_id >= 70]
df = df[df.symbol_id <= 80]
data_vect = []
targets = []

#The image consists of an array of arrays, this is why we need to 
#transform it to a single dimension [array flattening]
for index, row in df.iterrows():
    img = scipy.misc.imread(row['path'], 1, 'L')
    img = img.flatten()
    data_vect.append(img)
    targets.append(row['latex'])

```
2. Splitting our data in training & test sets/targets
```python
training_data, test_data, train_target, test_target = train_test_split(data_vect, targets, train_size=0.8)
print('training_data size = ', len(training_data[0]))
print('test_data size = ', len(test_data[0]))

```
3. Creating & fitting to our data a logistic regression model
```python
model = LogisticRegression()
ovr = OneVsRestClassifier(model).fit(training_data, train_target)

```
4. Creating & fitting to our data a simple majority classifier [the cheater's way]
```python
dummy = DummyClassifier('most_frequent')
dummy.fit(training_data, train_target)

#predicting & comparing
predictedOvr = ovr.predict(test_data)
predictedDummy = dummy.predict(test_data)
```
Let's see how everything looks:
```python
print('Real data')
print(np.asarray(test_target))
```
output will be:
```
Real data
['1' '4' '1' '8' '1' '5' '7' '9' '4' '0' '9' '4' '2' '6' '5' '8' '1' '9'
 '2' '2' '0' '0' '6' '6' '2' '2' '9' '8' '2' '4' '3' '6' '8' '6' '8' '5'
 '1' '0' '7' '0' '7' '1' '0' '6' '3' '1' '2' '4' '6' '6' '5' '0' '1' '6'
 '9' '3' '4' '7' '5' '5' '7' '2' '8' '9' '9' '0' '1' '3' '2' '3' '7' '2'
 '1' '1' '3' '8' '7' '0' '7' '2' '6' '8' '6' '1' '1' '2' '3' '7' '8' '9'
 '5' '7' '2' '1' '3' '6' '4' '1' '8' '1' '2' '7' '2' '4' '1' '5' '2' '2'
 '2' '3' '7' '3' '1' '3' '3' '2' '1' '2' '2' '9' '7' '0' '6' '6' '8' '8'
 '0' '4' '4' '0' '6' '7' '0' '2' '1' '2' '2' '5' '4' '4' '8' '3' '6' '7'
 '6' '2' '9' '7' '7' '7' '8' '5' '4' '9' '0' '0' '5' '6' '9' '1' '0' '6'
 '3' '7' '8' '5' '8' '2' '6' '1' '6' '9' '3' '3' '0' '2' '2' '6' '2' '2'
 '2' '3' '0' '3' '3' '3' '3' '3' '1' '0' '0' '5' '8' '3' '9' '0' '8' '6'
 '0' '0' '8' '3' '0' '5']
```
```python
print('Majority classifier result')
print(predictedDummy)
print(Majority classifier accuracy:', accuracy_score(test_target,predictedDummy))
```
output will be like:
```
Majority classifier result
['0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0'
 '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0'
 '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0'
 '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0'
 '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0'
 '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0'
 '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0'
 '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0'
 '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0'
 '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0'
 '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0' '0'
 '0' '0' '0' '0' '0' '0']
Majority classifier accuracy: 0.117647058824
```
```python
print('OVR predictor result')
print(predictedOvr)
print('OVR accuracy:', accuracy_score(test_target,predictedOvr))
```
output will be like:
```
OVR predictor result
['1' '4' '1' '8' '1' '5' '7' '9' '4' '0' '1' '4' '2' '6' '5' '8' '1' '3'
 '2' '2' '0' '0' '6' '6' '2' '2' '9' '8' '2' '4' '3' '6' '8' '6' '8' '5'
 '1' '0' '7' '0' '7' '1' '1' '6' '3' '9' '2' '1' '6' '6' '5' '0' '1' '6'
 '9' '9' '4' '7' '5' '5' '7' '2' '4' '9' '9' '0' '1' '3' '1' '3' '7' '2'
 '1' '1' '3' '8' '7' '0' '7' '2' '6' '8' '6' '1' '1' '2' '3' '7' '8' '9'
 '5' '7' '2' '1' '3' '6' '1' '1' '8' '1' '2' '7' '4' '4' '1' '6' '2' '2'
 '2' '5' '7' '9' '1' '3' '3' '2' '1' '2' '2' '9' '7' '0' '6' '6' '8' '3'
 '0' '1' '4' '0' '6' '7' '0' '2' '1' '2' '2' '5' '9' '6' '8' '3' '6' '7'
 '6' '2' '9' '7' '7' '7' '8' '5' '1' '8' '0' '0' '0' '6' '9' '1' '0' '6'
 '3' '7' '8' '5' '8' '2' '6' '1' '6' '1' '3' '3' '0' '2' '2' '6' '2' '2'
 '2' '3' '0' '3' '3' '3' '3' '7' '1' '0' '0' '5' '2' '3' '9' '0' '8' '0'
 '0' '0' '8' '3' '0' '5']
OVR accuracy: 0.882352941176
```
5. And now, your favorite part...
```python
fig = plt.figure(9)
k = 331 #hardcoded subplot code to generate 3x3 subplots using the loop

for i in range(0, len(test_target)):
    if(test_target[i]!=predictedOvr[i]):
        im = test_data[i].reshape((32,32))
        ax = plt.subplot(k)
        ax.set_axis_off()
        ax.title.set_text("Predicted: "+predictedOvr[i]+"("+test_target[i]+")")
        plt.imshow(im)

        # again hardcoded so it breaks after we have eg 9 samples to show
        k+=1
        if(k>339):
            break

plt.tight_layout()
plt.show()
```
![](https://github.com/HY-TKTL/intro-to-data-science-2017/blob/master/wk3ex2.png)


# Exercise 3

Check out the Jupyter Notebook [here](https://github.com/HY-TKTL/intro-to-data-science-2017/blob/master/exercise3.ipynb)