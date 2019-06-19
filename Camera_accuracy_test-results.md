# Camera_accuracy_test results

To measure the accuracy of our vision system we did an test with the UR3. The UR3 moved in a crossed pattern above an object and scanned at 40 stopping points within the cross pattern. The scanning is done using the **_post_processing_test_measuring_precision.py_** and the **_post_processing_v2_measuring_precision.py_** script in the camera_accuracy_test package. The image below shows how our test looked like:

![](https://github.com/RoboHubEindhoven/suii_image_processing/blob/master/images/accuracy_test.png)

How the package works will be shown **__**. 

The **_ post_processing_v2_measuring_precision.py_** publish a tf every time it scanned. All the tf's will be saved in a file. For our accuracy test we compare all the x and y values of all the taken tf's.

To determine the precsion we plodded our tf x and y values. 

![](https://github.com/RoboHubEindhoven/suii_image_processing/blob/master/images/distance_tube_result.png)

As you can see accuracy in x and y direction is differently. To accuracy value we calculate a standard diviation. Standard deviation is a measure of how spread the data is, meaning the amount of variation of a set of data around the mean. Standard deviation is expressed with the symbol σ. To visualize the sigma we show an example plot below:

 ![](https://en.wikipedia.org/wiki/Standard_deviation#/media/File:Standard_deviation_diagram.svg)

As we can see 68.2 percent deviation is represented as σ. For a deviation of 95.4 percent we are going to find 2σ. This is meaning that 95 percent of the measurements are between the +/- outcome value around the mean. This value will be given for the x and y accuracy of the system. You can find more information about deviations [here](https://en.wikipedia.org/wiki/Standard_deviation).

## Results

For the results will will show for every used RoboCup object a 2d plot of the scanned center points and give the calculate second deviation. 



## Conclusion
