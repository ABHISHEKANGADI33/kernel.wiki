import pandas as pd

df1 =pd.DataFrame(np.vstack([y,x]).T,columns=['X1','X2'])

df1['Y']=0

df2 =pd.DataFrame(np.vstack([y1,x1]).T,columns=['X1','X2'])
df2['Y']=1

df = df1._append(df2)

df.head(5)

plt.plot(df2)\
![download](https://github.com/ABHISHEKANGADI33/kernel/assets/105427401/9da1bc07-fe9c-4e21-bb51-7b1dc83a3742)

x1 = np.linspace(-5.0, 5.0, 100)\
y1 = np.sqrt(5**2 - x1**2)\
y1=np.hstack([y1,-y1])\
x1=np.hstack([x1,-x1])\
plt.plot(y1)\
![download](https://github.com/ABHISHEKANGADI33/kernel/assets/105427401/125c329f-54e3-43d4-9835-6d442855e347)
plt.scatter(y,x)\
plt.scatter(y1,x1)\
![download](https://github.com/ABHISHEKANGADI33/kernel/assets/105427401/42ecd118-08dc-4c4c-9ea7-fff78cd193c0)
import pandas as pd\
df1 =pd.DataFrame(np.vstack([y,x]).T,columns=['X1','X2'])\
df1['Y']=0\
df2 =pd.DataFrame(np.vstack([y1,x1]).T,columns=['X1','X2'])\
df2['Y']=1\
df = df1._append(df2)\
df.head(5)\
plt.plot(df2)\
![download](https://github.com/ABHISHEKANGADI33/kernel/assets/105427401/67b1a550-31a8-4fa3-a478-afc3af1cb93c)
X = df.iloc[:, :2]  \
y = df.Y\
plt.plot(y)\
![download](https://github.com/ABHISHEKANGADI33/kernel/assets/105427401/96b5c37d-0727-4fbd-976a-4b5d09062e3b)\
y\
0      0\
1      0\
2      0\
3      0\
4      0\
      ..\
195    1\
196    1\
197    1\
198    1\
199    1\
Name: Y, Length: 400, dtype: int64\
from sklearn.model_selection import train_test_split\
X_train,X_test,y_train,y_test=train_test_split(X,y,test_size=0.25,random_state=0)\
from sklearn.svm import SVC\
classifier=SVC(kernel="linear")\
classifier.fit(X_train,y_train)\
from sklearn.metrics import accuracy_score\
y_pred = classifier.predict(X_test)\
accuracy_score(y_test, y_pred)\
0.45\
df.head()\


We need to find components for the Polynomical Kernel\
X1,X2,X1_square,X2_square,X1*X2\
df['X1_Square']= df['X1']**2\
df['X2_Square']= df['X2']**2\
df['X1*X2'] = (df['X1'] *df['X2'])\
df.head()\
Independent and Dependent features\
X = df[['X1','X2','X1_Square','X2_Square','X1*X2']]\
y = df['Y']\
y\
X_train, X_test, y_train, y_test = train_test_split(X, y,test_size = 0.25, random_state = 0)\
X_train\
import plotly.express as px

fig = px.scatter_3d(df, x='X1', y='X2', z='X1*X2', color='Y')\
fig.show()\
fig = px.scatter_3d(df, x='X1_Square', y='X1_Square', z='X1*X2',color='Y')\
fig.show()\
classifier = SVC(kernel="linear")\
classifier.fit(X_train, y_train)\
y_pred = classifier.predict(X_test)\
accuracy_score(y_test, y_pred)\



![newplot](https://github.com/ABHISHEKANGADI33/kernel/assets/105427401/df4bce38-769c-43f0-938a-32ce9f701b57)

![newplot (1)](https://github.com/ABHISHEKANGADI33/kernel/assets/105427401/f72909ba-97da-45d3-948c-5d56d49e06cb)
