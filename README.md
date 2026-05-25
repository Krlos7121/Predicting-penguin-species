# Predicting-penguin-species
Carlos Iván Fonseca Mondragón | A01771689

## Introduction

This project attempts to predict one of three penguin species through variables such as **flipper length** or **body mass**. This repo currently includes the ETL file used to manipulate our dataset, and is not yet a full model implementation. 

## Prerequsites and dependencies
* Python 3.11
* Pandas
* Matplotlib
* Scikit-learn
* penguin_size.csv - Obtained through the following [link](https://www.kaggle.com/datasets/amulyas/penguin-size-dataset/data)

## Features and functionality 
1. CSV Handling: The CSV is first converted to a Pandas DataFrame with the use of:
```python
pd.read_csv()
```
2. After migrating our dataset to a DataFrame, we can gather some basic info with the use of the following commands:
```python
penguins_df.info()
penguins_df.describe()
```
3. Since we currently have some missing values, It'd be best to drop the columns containing teh with the use of
```python
penguins_df.dropna()
```
4. Next, all numeric values must be normalized, since some features measure size, while others measure weight. This is done through the use of the following commands, with the help of MinMaxScaler()
```python
scaler = MinMaxScaler()
columnas_numericas = ['culmen_length_mm', 'culmen_depth_mm', 'flipper_length_mm', 'body_mass_g']
penguins_df_clean[columnas_numericas] = scaler.fit_transform(penguins_df_clean[columnas_numericas])
penguins_df_clean.head()
```
5. Finally, we're ready to split the data into train/test sets, before exporting these results to a new CSV. Since we want to predict the species, we'll make that our **target variable**, and we'll split the data using _sklearn_'s **train_test_split**, with a 80/20 split. I used a random seed of 42 so you can reproduce these results at home!
```python
X = penguins_df_clean.drop('species', axis=1)  
y = penguins_df_clean['species'] 

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)
```
6. Now, let's export our processed data in a CSV format
```python
train_df.to_csv('penguins_train.csv', index=False)
test_df.to_csv('penguins_test.csv', index=False)
```

As a bonus, I plotted some graphs with species, island and sex distributions to get a preliminary grasp at the data I'll be working on during weeks to come. To check the full code and graphs, head over to **pengETL.ipynb**!
