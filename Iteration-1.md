Iteration 1 Implementation <br>
Team 2<br><br>

Our Android app opens with a default image and options to analyze it:<br>
![](https://github.com/datarocksAmy/BigDataProject/blob/master/Reports/Project%20Report%201/Documentation/Screenshots/bonsai-launch.png)<br><br>

If no photo is taken, after the user presses the Spark button, the locally running Spark server is connected and the image is analyzed via the image classification program.  The results are then displayed below the buttons:<br>
![](https://github.com/datarocksAmy/BigDataProject/blob/master/Project%20Report%201/Documentation/Screenshots/default-results.png)<br><br>


If the take photo button is pressed, a photo options screen opens:<br>
![](https://github.com/datarocksAmy/BigDataProject/blob/master/Reports/Project%20Report%201/Documentation/Screenshots/default-results.png)<br><br>

The phone's camera is then launched.  After a photo is taken, it appears on this screen:<br>
![](https://github.com/datarocksAmy/BigDataProject/blob/master/Reports/Project%20Report%201/Documentation/Screenshots/after-photo.png)<br><br>

When OK is pressed, the user returns to the image classification screen.  Here, they can choose between Spark, Clarifai, or Tensor Flow:<br>
![](https://github.com/datarocksAmy/BigDataProject/blob/master/Reports/Project%20Report%201/Documentation/Screenshots/launch-with-photo.png)<br><br>

Currently, only the Spark program is connected.  This is also just using sample data to test the code, so my photo will not be correctly analyzed. The intention is to take photos of KC landmarks and analyze them using our trained KC landmark dataset.  In future iterations, we will add voice commands, the Clarifai and TensorFlow analysis, and better Android UI as we become more familiar with Android.
