import pandas as pd

df1 =pd.DataFrame(np.vstack([y,x]).T,columns=['X1','X2'])

df1['Y']=0

df2 =pd.DataFrame(np.vstack([y1,x1]).T,columns=['X1','X2'])

df2['Y']=1
df = df1._append(df2)
df.head(5)
plt.plot(df2)
