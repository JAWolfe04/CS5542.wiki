* [Introduction](#Introduction)
* [Dataset](#Dataset)
* [Analysis](#Analysis)
* [Github](#Github)
* [Youtube Video](#Youtube-Video)
* [References](#References)

# Introduction
**Lesson Overview:**   
In this lesson, we will be using Google Drive to store a dataset, mount it to a Google Collab notebook, perform analyses on the data using python and Pandas library then save the notebook to a Github repository that we have created along with an accompanying wiki.

**Programming Elements:**  
Please complete the following:
1. Download the [Dataset](https://umkc.box.com/s/y3niwfccpumnzbkyunwyznngb1xtd7a6) into your google drive
2. Mount the google drive to Google Collab notebook and read the data using python Pandas library
3. Perform 3 data analysis tasks on the data
4. Create the Github repository
5. Save the Colab notebook in your Github repository

Please write a wiki document and include:
1. Screenshot of the GitHub repository
2. Screen shots of code and Data analysis tasks 
3. Include the video (url of your YouTube video) of all the tasks that you have performed in the wiki page 
4. Complete the Feedback form 

# Dataset
[Dataset Source](https://github.com/JAWolfe04/CS5542/blob/master/ICP1/Documentation/Data.csv)  

The first part of this ICP involved downloading the dataset and saving it to my Google Drive. The following screenshot shows the Data.csv file in my Google drive.  

![Download and Save to Google Drive](https://github.com/JAWolfe04/CS5542/blob/master/ICP1/Documentation/GoogleDrive.png)  

The next step was to mount the Google drive to the Google Collab notebook to be able to use the Data.csv. The following shows mounting of the Google drive to Google Collab:  

![Mount Google Drive](https://github.com/JAWolfe04/CS5542/blob/master/ICP1/Documentation/MountDrive.png)  

# Analysis
[Source Code](https://github.com/JAWolfe04/CS5542/blob/master/ICP1/Sources/CancerDataInterpretation.ipynb)  

The first step was to import required libraries that would be used through out the analysis.  

```
import seaborn as sns
import pandas as pd
from scipy import stats
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler
from sklearn.neighbors import KNeighborsClassifier
from sklearn.metrics import confusion_matrix
```

The next steps were to import the dataset from the mounted Google drive and check the contents.  

```
data = pd.read_csv('/content/drive/My Drive/Data.csv')
data.head(10)
``` 

After checking the data, I saw there were columns I wouldn't need and other columns that needed spaces replaced with underscores to keep with the naming format.

```
data.rename(columns = {'concave points_mean' : 'concave_points_mean', \
                         'concave points_worst':'concave_points_worst'}, \
              inplace = True)
data = data.drop(columns=['id','Unnamed: 32'])
```

Next, I wanted to divide the data into a groups of diagnoses of Benign and Malignant then compare the groups for each feature to determine which are statistically significant.

```
benign = data.groupby('diagnosis').get_group('B').drop(columns=['diagnosis'])
malignant = data.groupby('diagnosis').get_group('M').drop(columns=['diagnosis'])

for i in range(0, len(benign.columns)):
  print(i, benign.columns[i], "-", stats.ttest_ind(benign.iloc[:, i], malignant.iloc[:, i], equal_var = False, nan_policy = 'omit')[1])
```

The results showed that perimeter_worst and concave_points_worst would be good to use to distinguish between benign and maligant groups. The following screen shots show the results of the T-tests and distribution plots of perimeter_worst and concave_points_worst for benign and maligant groups.  

![T-tests](https://github.com/JAWolfe04/CS5542/blob/master/ICP1/Documentation/TTests.png)  

![Plots](https://github.com/JAWolfe04/CS5542/blob/master/ICP1/Documentation/DistPlots.png)  

The perimeter_worst and concave_points_worst features and labels benign and maligant were then used to create a K-nearest neighbor classifier.

```
values = data.iloc[:,[22,27]].values
labels = data.iloc[:,[0]].values
```

This data was then divided into training and testing sets and standardized to account for size differences.  

```
values_train, values_test, labels_train, labels_test = train_test_split(values, labels, 
                                                                        test_size = 0.25, random_state = 0)

sc = StandardScaler()
values_train = sc.fit_transform(values_train)
values_test = sc.transform(values_test)
```

The model was then generated from the training data using the default K=5.  

```
classifier = KNeighborsClassifier()
classifier.fit(values_train, labels_train)
```

Finally, the test data was used to determine the accuracy of the model, which was 88%.  

```
labels_pred = classifier.predict(values_test)
cm = confusion_matrix(labels_test, labels_pred)
total = cm[0][0] + cm[0][1] + cm[1][0] + cm[1][1]
acc = (cm[0][0] + cm[1][1]) / total
print("accuracy =", acc)
```

![K-nearest neighbor](https://github.com/JAWolfe04/CS5542/blob/master/ICP1/Documentation/KNN.png)  

# Github

I already had a Github account and did not need to create one, so all that remained to do was to create the repo for the class. The following screenshot shows the creation of the repo:  

![Create Repo](https://github.com/JAWolfe04/CS5542/blob/master/ICP1/Documentation/CreateRepo.png)  

Next, I needed to save the code from the Google Collab to my newly created Github repo. The following screenshot shows saving of the notebook to Github using the repo and providing ICP 1/Sources/ before the name of the file to give it a destination in the repo:  

![Save to Github](https://github.com/JAWolfe04/CS5542/blob/master/ICP1/Documentation/SaveToGithub.png)  

# Youtube Video
[![Video Demonstration](https://img.youtube.com/vi/XI4L2f5U1NM/0.jpg)](https://www.youtube.com/watch?v=XI4L2f5U1NM)

# References
1. [KNN in Python](https://towardsdatascience.com/knn-in-python-835643e2fb53)