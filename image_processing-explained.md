# Image_processing explained

In this wiki we are going to explain the code that is used, and the theory behind the used vision approaches. The actual code can be found on: [image_processing code](https://github.com/RoboHubEindhoven/suii_image_processing/tree/master/src). Image processing only makes use of python scripts. This enables the possibility to integrate this solution en every environment which supports python scripts and we are not depending on using ROS!

## The code design

For design our software we made a class diagram as shown below:

![](https://github.com/RoboHubEindhoven/suii_image_processing/blob/master/images/image_processing.jpg)

_**fig 1:** image_processing_class_design_

## How it works
As you can see we use two classes, PostProcessingTest and PostProcessing. The class PostPorcessingTest is used in the script post_processing_test.py. The class PostProcessing is used in the script post_processing_v2.py. Shown is that the class PostProcessingTest uses methods of the class PostProcessing. The PostProcessingTest file is used for testing the main code, PostProcessing. The way we call methods from PostProcessing within PostProcessingTest, can be used in other software pieces such as **_point to mairians code_**. The result of the post_processing_v2.py will look as followed:
![](https://github.com/RoboHubEindhoven/suii_image_processing/blob/master/images/WhatsApp%20Image%202019-06-07%20at%2011.28.57%20AM.jpeg)

## The codes explained
We will roughly explain what functions are used in the codes and how they work.

## post_processing_test.py

This python script is only used to use post_processing_v2.py without the need of the rest of the Suii! This makes sure that you can use this piece of software on it's own and is easily integrateble in other systems. 

In the class PostProcessingTest we are only using two methods, __init__ and postprocessing_test. 

### __init__
__init__ is used to call the method postprocessing_test and create a object of type PostProcessing. This type is a method from the python script post_processing_v2.py. 

### postprocessing_test
In this method we configure and open the video stream from the BlasterX Senz3D camera. After this we call the three methods from the script post_processing_v2.py. The function that are called are:
* build_center
* build_view
* reset_view

**build_center:** In build_center, you will get a orientation and the rotation of an object. You need to send the name of the object, the ROI, determined by YOLO or hard code yourself, your image, and a true or false Boolean. The true or false will enable or disable debug mode in the code. In debug mode the code will display it's result and print the result values. The method build_center returns a true if it successfully found the orientation and rotation of the requested object.

**build_view:** The data from build_center is stored in a list. This will enable the possibility to call build_center for multiple objects. With build_view you can request the list. The list contains the name of the object, the x and y of the center point of the object in meters and the rotation radians.

**reset_view:** Reset_view will clear the the list created by build_center.

## post_processing_v2.py

This python script is the main code for processing images. We are going to explain the used methods and some additional theory behind the used functions.

### __init__:
In the __init__ we define variables which are used throughout the whole code. We load data for undistorting images and we calculate the ratio between pixels and actual millimeters.

### build_center:
As already discussed, in build_center we get the rotation and orientation of an object. In build_center we are pointing to different methods within the code to filter images, get contours, determine the measurements of the object and the center point, get the rotation and draw and recalculate the results. Build_center will append the resulted data in a list. The data contains object name, x, y and theta. X and y are given in meters, theta in radians.

### build_view:
This method can be called to return the list containing the data object locations.

### reset_view:
This method can be called to clear this object list.

### get_filter_vals:
In this method we are comparing the requested object name with different lists. These lists are created to determine which values will be used the Bilateral filter and the Canny edge detection. Due to the fact that we have different colored objects and process an RGB image, different values where necessary to have a stable vision solution. These filter values will be returned.

### filter_img:
In this method we are undistorting, blurring and grayscaling an image. The grayscaled image will than be used to determine all the edges of the grayscaled image using the canny edge detection. The undistorted image and the resulted edges will be returned.

**_undistort:_** this function will transform the image to compensate for lens distortion, meaning that we can have more accurate result all over the scanned area. Before u can use the undistort function, you need to calibrate the camera. This is explained in **_point to camera_calibration wiki_**. This will output the necessary output matrixes needed to undistort the image. You can find more information about the undistorting an image in [this](https://docs.opencv.org/2.4/modules/imgproc/doc/geometric_transformations.html) link.

**_blurring:_** Blurring the image is done using a Bilateral filter. This filter reduces unwanted noise in images and can keep the edges fairly sharp. This is ideal in our situation due to the fact that we to find the edges of an object! Reducing the noise in an image is needed to optimize our stability of our vision system. You can find more information about this filter in the [this](https://docs.opencv.org/2.4/modules/imgproc/doc/filtering.html?highlight=bilateralfilter#bilateralfilter) link. Fine tuning the filter setting is done using the **_filter_calibration.py_** file.

**_Grayscaling:_** 
To prepare the blurred image for the canny edge detection, we convert the RGB image to a grayscaled image using the cvtColor function.

**_Canny Edge Detection:_**
The Canny edge detection enables you to detect the edges of objects in an image using the Canny algorithm. To fine tune the resulted edges you can fill in two threshold values. The smallest value between threshold1 and threshold2 is used for the edge linking. For more information about the Canny Edge Detection you can check [this](https://en.wikipedia.org/wiki/Canny_edge_detector) link.

### get_contours:
In this method we are detecting contours from the determined edges. These contours will be returned. For finding contours the function findContours is used. Contours can be described as a curve joining continuous points, having the same color or intensity. This is function is widely used for shape analysis, object detection and recognition. For more information about finding contours you can check [this](https://docs.opencv.org/3.3.1/d4/d73/tutorial_py_contours_begin.html) link.

### get_biggest_rect:
In this method we are going to find the largest possible rectangle around the determined contour. The center of the rectangle is used for the orientation of the object. We draw a line for determining the rotation of the object. Furthermore we are checking, before determining the rectangle, if the center of the contour is withing the given ROI. Doing this we exclude all the found contours outside the ROI. The contour area is checked if it is above a certain threshold. Due to this only large contour areas are processed. The function used for the rectangle is minAreaRect. This will find a rotated rectangle of the minimum area enclosing the contours. This is done for all the giving contours, and compared with each other. The biggest rectangle will be the rectangle of the outer contour of the object! This is used for detecting the center of the object. The function fitLine is used for easily calculating the rotation of the object. It will draw a line through the object, which values we later use to calculate the rotation of the object. More information about minAreaRect and fitLine can be found [here](https://docs.opencv.org/2.4/modules/imgproc/doc/structural_analysis_and_shape_descriptors.html?highlight=minarearect).

### calculate_draw_result:
If there is a successful center point detect, the results of the x, y and theta will be calculated and drawn on an image and the data will be returned. If the software couldn't find contours within the ROI, a False an zeros will be returned. The image can be used for debugging. The result of x and y in pixels will be recalculated in meters. This is needed for other software to broadcast this data as a transformation. with the function math.atan2 we calculate the rotation of the object in radians. We use the outcome values of the fitLine function and the center point of the rectangle


