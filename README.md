Dimensionality Reduction & Data Visualization Using PCA 

Name: Deep Yadav 

  Project Overview 
  
In this project, I worked with the Wine Quality Dataset to understand how dimensionality reduction can be used to make data easier to analyze and visualize. 
The Wine Quality Dataset contains different chemical properties of wine, such as acidity, sugar, chlorides, pH, sulphates, and alcohol. Since there are many features, it is difficult to visualize all of them together. 
To solve this problem, I used Principal Component Analysis (PCA). PCA reduces the number of features while trying to keep the important information present in the original data. 
First, I loaded the dataset using Pandas. Then I separated the input features from the wine quality column. After that, I standardized the features using StandardScaler. 
Finally, I applied PCA and reduced the data to two principal components. These two components were plotted on a graph using Matplotlib. I also calculated the explained variance to understand how much information was retained after reducing the dimensions. 
 
  Objective 
  
The main objectives of this project are: 

•	To understand dimensionality reduction. 

•	To standardize the features of the dataset.

•	To apply PCA to the Wine Quality Dataset. 

•	To reduce the original features to two dimensions. 

•	To visualize the reduced data. 

•	To understand explained variance. 

•	To observe patterns in the wine data. 
 
  Dataset 
  
I used the Wine Quality Dataset provided by the UCI Machine Learning Repository.

Dataset: Wine Quality Dataset 

Source: UCI Machine Learning Repository 

Dataset Link:  
https://archive.ics.uci.edu/ml/machine-learning-databases/wine-quality/winequality-red.csv  
  
The dataset contains information about different properties of wine. Some of the features are: 

•	Fixed acidity 

•	Volatile acidity 

•	Citric acid 

•	Residual sugar 

•	Chlorides 

•	Free sulfur dioxide 

•	Total sulfur dioxide 

•	Density 

•	pH 

•	Sulphates 

•	Alcohol 

There is also a quality column that represents the quality score of the wine. 
 
  Tools and Technologies Used 
  
Programming Language 

•	Python 

Libraries 

•	Pandas 
•	NumPy 
•	Scikit-learn 
•	Matplotlib 

Machine Learning Technique 

•	Principal Component Analysis (PCA) 
•	Dimensionality Reduction 

Other Technique 

•	Feature Standardization 
•	Data Visualization 
 
 
  Steps Performed 
  
Step 1: Load the Dataset 

I loaded the Wine Quality Dataset using Pandas. 

The dataset is in CSV format and uses ; as the separator.

Step 2: Separate Features 

I separated the quality column from the other columns. 

The chemical properties were used as input features, while the quality value was kept separately. 

Step 3: Standardize the Features 

The features have different ranges. For example, alcohol, pH, and sulfur dioxide have different numerical scales. 

Therefore, I used StandardScaler to standardize the features. 

After standardization, the features have a similar scale, which makes PCA more effective. 

Step 4: Apply PCA 

I applied PCA using Scikit-learn. 

I selected two principal components because the purpose of this project is to visualize the highdimensional data in a two-dimensional graph. 

The original features were therefore transformed into: 

•	Principal Component 1 

•	Principal Component 2 

Step 5: Visualize the Data 

I created a scatter plot using Matplotlib. 

The X-axis represents Principal Component 1, and the Y-axis represents Principal Component 2. 

The colors represent different wine quality values. 

Step 6: Check Explained Variance 

I calculated the explained variance ratio of the principal components. 
 
This tells me how much of the information or variation from the original dataset is represented by each principal component. 
 
  Screenshots / Work Evidence 
  
The following screenshots can be added to show my work: 

Screenshot 1: Dataset 

<img width="951" height="564" alt="image" src="https://github.com/user-attachments/assets/d95fd3f7-e53d-410d-9b33-23ba0518e2c0" />

 
Caption: Wine Quality Dataset loaded using Pandas. 

Screenshot 2: Standardized Data 

<img width="940" height="308" alt="image" src="https://github.com/user-attachments/assets/bf6fbb4d-fc8f-48d6-b15b-8e87eab0ec53" />

  
Caption: Features after standardization using StandardScaler. 

Screenshot 3: PCA Output 

<img width="375" height="190" alt="image" src="https://github.com/user-attachments/assets/13644bd2-6938-4254-b880-d8fa7d85641d" />

  
Caption: Data transformed into two principal components. 

Screenshot 4: PCA Graph 

<img width="940" height="718" alt="image" src="https://github.com/user-attachments/assets/674736f4-6015-4d3a-b671-b9008f7a81c0" />

  
Caption: Two-dimensional visualization of the Wine Quality Dataset using PCA.

Screenshot 5: Explained Variance Graph 

<img width="940" height="715" alt="image" src="https://github.com/user-attachments/assets/16cc986e-b052-4329-a503-166a3cd41f5b" />

   
Caption: Cumulative explained variance for different principal components. 

 Results 
 
After applying PCA, the original features were converted into two principal components for visualization. 

The program gives the explained variance for both components. 

Principal Component 1: 0.2817393127881727 

Principal Component 2: 0.17508269905476767 

Total variance explained by PC1 and PC2: 0.45682201184294036 

I will fill these values using the actual output from my program.

The PCA graph helps to see how the wine samples are distributed after dimensionality reduction. Some points may appear closer together, while others may be farther apart. The colors help compare the distribution of different wine quality values. 
 
  Understanding Explained Variance 
  
Explained variance tells us how much of the variation in the original dataset is captured by the principal components. 

For example, if the first two components together explain 50% of the variance, it means that the two-dimensional graph represents about half of the variation present in the original features. 
If more components are used, more information from the original dataset can usually be retained. 

The cumulative explained variance graph helps determine how many components are needed to retain a particular amount of information. 

  Advantages of PCA 
  
PCA has several advantages: 

•	It reduces the number of features. 

•	It makes high-dimensional data easier to visualize. 

•	It can remove some redundant information. 

•	It helps find important patterns in the data. 

•	It can make some machine learning tasks easier and faster. 
 
  Limitations of PCA 
  
PCA also has some limitations: 

•	Some information can be lost when dimensions are reduced.

•	Principal components can be difficult to understand because they are combinations of several original features. 

•	PCA works mainly with linear relationships. 

•	Features should generally be scaled before applying PCA. 
 
External Link 
  

Dataset Source: https://archive.ics.uci.edu/ml/datasets/Wine+Quality 
 
 Conclusion 
 
In this project, I learned how dimensionality reduction can be used to simplify a dataset with many features. 
I used the Wine Quality Dataset and first standardized its features. Then I applied Principal 
Component Analysis to reduce the data to two dimensions. The reduced data was visualized using a scatter plot. 
I also used explained variance to understand how much information was retained by the principal components. 
Overall, this project helped me understand how PCA can be useful for analyzing and visualizing highdimensional data. 
 
