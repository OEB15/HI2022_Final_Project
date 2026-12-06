# HI_2022
Final Project for HI2022
# Step 1: Finding a Publically Available Dataset
I chose to use the breast cancer dataset provided in the project description. I downloaded it from Kaggle as a csv, renamed it Breast_Cancer.csv, and imported it into my Google Drive.
# Step 2: Loading the Dataset Into Python
I mounted to Google Drive and loaded the Breast_Cancer file into Python. To begin exploring, I looked at the first 5 rows of data. Then, using dataset.info(), I saw that the dataset has a total of 569 entries with 33 columns.
I identified my outcome variable, diagnosis, and noticed that it was not encoded numerically. I address this in Step 4. I saw that two columns, id and Unnamed: 32 were irrelevant to my analysis. I dropped them from the dataset, then looked at the first 5 rows again to ensure I did so correctly. 
# Step 3: Data VIsualization
I first sorted my data into malignant and benign entries based on the outcome variable, as differences in this group are what is most interesting to me. My first chart is a box-plot that plots tumor radius by diagnosis. In this chart, it is clear that malignant tumors tend to have higher radii than benign ones, and that malignant ones have a larger range of radii overall.
My next set of charts is two histograms that show the difference in tumor texture distribution between benign and malignant diagnoses. The distribution for malignant tumors is centered on a higher value than benign tumors, and the maximum texture value is greater for malignant tumors than benign. 
My third chart is a scatter plot comparing the mean area and concavity of tumors with different colors of datapoint indicating whether they were malignant or benign. Visually, it is apparent that the largest tumors with the most severe concavity in this dataset are all malignant. For malignant tumors, there also appears to be a clear positive correlation between area and concavity. The same trend is not present for benign tumors. 
# Step 4: Making the Dataset Available for Supervised ML Algorithms
As mentioned in Step 2, the outcome variable of this dataset was not encoded numerically. To address this, within the diagnosis variable I replaced "B" (for benign) with "0" and "M" (for malignant) with "1". This makes it appropriate for a ML algorithm.
Then I separated my variables (X) and my outcome (Y). Looking at the variables, they were all on different scales. Some ranged from zero to one, while others reach the hundreds or thousands. To make this more accessible for a ML algorithm, I normalized all variables. 
# Step 5: Building and Evaluating ML Predictive Models
In this project, I used Decision Tree and Naive Bayes to train two predictive models. To promote more accurate results, I used K-fold cross validation with a k of 10. For Naive Bayes, the average accuracy, precision, and recall across all 10 folds on the test dataset were 0.94, 0.95, and 0.89, respectively. The accuracy, precision, and recall of the Decision Tree model were 0.93, 0.91, and 0.90.
# Step 6: Comparison the Decision Tree and Naive Bayes Models
.....
# Step 7: Conclusion:
.......
