
Lab Assignment-1

Team Members:
Manaswini Vedula -35
Aarthi Nagireddy -24
Yamini Saraswathi Bominneni -10

Youtube link: https://youtu.be/Q7BKF7GYZq0 

Introduction: This lab work focuses on basic concepts of python programming, Web Scraping, Natural Language Processing and building various machine learning using Python in-inbuilt libraries like numpy, pandas and sklearn.

Objective: To implement below tasks
1.	String Operations using python
2.	Lists, Tuples, Sets, and Dictionaries
3.	Inheritance
4.	Web Scraping 
5.	Naive Bayes, SVM and KNN implementation
6.	K-Means Clustering
7.	Implementing Natural Language Processing
8.	Multiple Linear Regression

Requirements:
1.	PyCharm IDE
2.	Python 3
3.	Anaconda Interpreter

WorkFlow:
Task-1: To find the Largest substring of a given string without repeating characters.

Approach:

1.Initally taken input from the console and storing the input in a variable.

2. Starting from second element checking each character with previous characters of the string

3. If the character matches the previous character then adding that result to the list and continue this process for the entire string length and finally displaying the output substring with maximum length from the available substrings.

Code:
 ![](https://github.com/aarthinagireddy/Python/blob/master/Lab%201/Screenshots/SS%201.1.png?raw=true)
Output:
 ![](https://github.com/aarthinagireddy/Python/blob/master/Lab%201/Screenshots/SS%201.2.png?raw=true)

Task-2: To create a dictionary from the list of tuples and to sort them according to the (subject,marks)

Approach:

1.Taking input statically in the program itself

2. creating an empty Dictionary 

3.checking whether the key element is already present in the dictionary. If it is present, then appending the value to the existing key else just adding the new key and value to the dictionary.

4. Now sorting the dictionary values based on (subjects, marks)






Code:
 ![](https://github.com/aarthinagireddy/Python/blob/master/Lab%201/Screenshots/SS%202.1.png?raw=true)
Output:
 ![](https://github.com/aarthinagireddy/Python/blob/master/Lab%201/Screenshots/SS%202.2.png?raw=true)

Task-3: To create a Airline booking Reservation system

Approach:

Flight class: created this class to display airlines and airplane number by using display_flight function
Employee class: this class for displaying the employee details using display_employee function
Passenger class: This class to take the input from console about the passenger.
Baggage class: This class takes input from the console about the baggage.
Fare Class: It is a multiple inherent class. It can access its Parent classes Passenger and Baggage and the fare has been calculated and finally the ticket has been displayed.

Code:
 
![](https://github.com/aarthinagireddy/Python/blob/master/Lab%201/Screenshots/SS%203.1.png?raw=true)



Output:
![](https://github.com/aarthinagireddy/Python/blob/master/Lab%201/Screenshots/SS%203.2.png?raw=true) 
Task-4: Fetching the clustering algorithm comparisons from the below link.
https://scikit-learn.org/stable/modules/clustering.html#clustering
Approach:
1.	Importing the Beautiful soup, requests and csv libraries
2.	From the given URL taking the table contents of the HTML file based on tags by using BeautifulSoup library.
3.	Then loading extracted headers and data with the into csv file.








Code:
 ![](https://github.com/aarthinagireddy/Python/blob/master/Lab%201/Screenshots/SS%204.1.png?raw=true)

Output:
 ![](https://github.com/aarthinagireddy/Python/blob/master/Lab%201/Screenshots/SS%204.2.png?raw=true)
 
Task-5: Apply the three classification algorithms Naïve Baye’s, SVM and KNN on the chosen data set after performing EDA and report which classifier gives a better result 
Approach:
1.	Importing pandas and numpy for data cleaning.
2.	Performing Exploratory Data Analysis like handling null values and correlation.
3.	Appling different algorithms to build model and predict output.
4.	Calculating accuracy score of three different classification algorithms to know which classifier is the best.

Code:
![](https://github.com/aarthinagireddy/Python/blob/master/Lab%201/Screenshots/SS%205.1.png?raw=true)
 




Output:
 ![](https://github.com/aarthinagireddy/Python/blob/master/Lab%201/Screenshots/SS%205.2.png?raw=true)

Observation: 
The Accuracy score of the model built using SVM is high when compared to the accuracy score of other classification algorithms.

Task-6: Apply K-means on the dataset and visualize the clusters using matplotlib or seaborn.
a. Report which K is the best using the elbow method.
b.  Evaluate with silhouette score or other scores relevant for unsupervised approaches (before applying clustering clean the data set with the EDA 
Approach:
1.	Importing pandas and numpy for data cleaning.
2.	Performing Exploratory Data Analysis .
3.	Find number of clusters required using elbow method.
4.	Appling kmeans algorithm to build model and evaluate model by calculating silhouette score.




Code:
 ![](https://github.com/aarthinagireddy/Python/blob/master/Lab%201/Screenshots/SS%206.1.png?raw=true)
Output:
 ![](https://github.com/aarthinagireddy/Python/blob/master/Lab%201/Screenshots/SS%206.2.png?raw=true)
![](https://github.com/aarthinagireddy/Python/blob/master/Lab%201/Screenshots/SS%206.3.png?raw=true)
![](https://github.com/aarthinagireddy/Python/blob/master/Lab%201/Screenshots/SS%206.4.png?raw=true)

 
 

Observation:
For the chosen dataset the optimal k value is 3 ( using elbow method)

Task-7: Read the data from given file and apply tokenization, lemmatization techniques, find all the trigrams and Extract the top 10 of the most repeated trigrams based on their count.
Go through the text in the file, find all the sentences with the most repeated tri-grams, extract those sentences and concatenate those and print the concatenated result.
Code:
 ![](https://github.com/aarthinagireddy/Python/blob/master/Lab%201/Screenshots/SS%207.1.png?raw=true)
Output:
 ![](https://github.com/aarthinagireddy/Python/blob/master/Lab%201/Screenshots/SS%207.2.png?raw=true)
Task-8: Create Multiple Regression by choosing a dataset and evaluate the model using RMSE and R2 and also report  if  you  saw  any  improvement before and after the EDA.
Approach:
1.	Import pandas and numpy for data cleaning.
2.	Build model using multiple regression and evaluate the model by calculating RMSE and R2 score.
3.	Apply EDA and calculate the RMSE and R2 score.
4.	Compare both the scores before and after applying EDA to see any improvements.

Code:
 ![](https://github.com/aarthinagireddy/Python/blob/master/Lab%201/Screenshots/SS%208.1.png?raw=true)
Output:
 ![](https://github.com/aarthinagireddy/Python/blob/master/Lab%201/Screenshots/SS%208.2.png?raw=true)
 ![](https://github.com/aarthinagireddy/Python/blob/master/Lab%201/Screenshots/SS%208.3.png?raw=true)
Observation
After removing null values and dropping features that are not correlated, the R2 score increased slightly and RMSE score decreased.

