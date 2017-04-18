### Team 2
### Iteration 2 Screenshots<br><br>

We added our dataset in Iteration 2, which includes three categories of images for KC fountains: J.C. Nichols Memorial Fountain, Muse of Missouri, and Children's Fountain.  For our Android app, first we added Clarifai functionality.  The app connects to Clarifai and currently only outputs all of the results after the Clarifai button is pressed:<br><br>

![](https://github.com/datarocksAmy/BigDataProject/blob/master/Reports/Project%20Report%202/Screenshots/Clarifai-app-output.jpg)
<br><br>

We may need to restrict the types of questions the user can ask when using the Clarifai api, since it will not fully identify our specific fountains.  It still recognizes the scene, though, and that there is a fountain.  Next we ran Spark with our own dataset using a Decision Tree algorithm.  The confusion matrix and output from the testing data were:<br><br>

![](https://github.com/datarocksAmy/BigDataProject/blob/master/Reports/Project%20Report%202/Screenshots/Spark-output-results.jpg)
<br><br>

The Spark testing was not very accurate with our dataset, only 48.6%.  We will need to work on improving accuracy with our next iteration.  We also tried the Random Forest algorithm and will try to work out errors in the next iteration.  For our Android app, the Spark output view after pressing the Spark button: <br><br>

![](https://github.com/datarocksAmy/BigDataProject/blob/master/Reports/Project%20Report%202/Screenshots/Spark-app-output.jpg)
<br><br>

It is also possible to take a picture using the phone's camera and submit it as input to Clarifai and Spark.  We will also improve the UI and the output format for the app in the next iteration.<br><br>

We also worked on Tensor Flow functionality.  For feature extraction: <br><br>
![](https://github.com/datarocksAmy/BigDataProject/blob/master/Source/Feature%20Extraction/featureExtractionProg.JPG)

### There are 3 categories: 
### 0: Muse of Missouri
### 1: Children's Fountain
### 2: J.C. Nichols Memorial Fountain

### After each run, we can get one pictures's label + SIFT feature vector.

### Here's a sample txt file result:
![](https://github.com/datarocksAmy/BigDataProject/blob/master/Source/Feature%20Extraction/featureExtractionProg1.JPG)