# Camera_calibration explained

This folder is used for calibrating the camera and determining filter settings for the **_post_processing_v2_** file. This folder contains the following python scripts:
* CamRead.py
* camera_calibration.py
* calibrate_img_from_configfile.py
* filter_calibration.py

## How it works
Camera's can have distortion in their images. The biggest distortions are radial and tangential distorions. Radial distortions cause straight lines to curve as we move away from the center of the object. The tangential distortion is caused by a lens that is not perfectly parallel aligned to the image plane, causing the image look nearer than expected. To compensate these distortion we use the undistort function from OpenCV. In this wiki page we are going to show how we solved this problem and explain which codes we used for this. For more information about distortion and how to solve this, you can check out [this](https://opencv-python-tutroals.readthedocs.io/en/latest/py_tutorials/py_calib3d/py_calibration/py_calibration.html#goal) link.

## How to use

### CamRead.py
First we need to make pictures of a chessboard for determining the distortion using the CamRead.py. This file is made for the BlasterX Senz3D camera. We printed out a chessboard and placed it in different ways under the camera. Your images will look like this: 
![](https://github.com/RoboHubEindhoven/suii_image_processing/blob/master/camera_calibration/calibration_13.png)
You can find the pictures we have used in the **_camera_calibration_** folder. Make sure you take pictures from the chessboard on different heights, weights and angles. 

### camera_calibration.py
Second we can start creating the calibration matrices. These matrices can than be used in any other code to undistort the images! The python script camera_calibration.py is used for this. **Note** that this program loads all the taken pictures present in the same folder where camera_calibration.py is stored and should only contain chessboard pictures. In this code we use again some OpenCV functions for creating the required calibration matrices. 
The following functions are used: [findChessboardCorner](https://docs.opencv.org/2.4/modules/calib3d/doc/camera_calibration_and_3d_reconstruction.html), [cornerSubPix](https://docs.opencv.org/2.4/modules/imgproc/doc/feature_detection.html#void%20cornerSubPix(InputArray%20image,%20InputOutputArray%20corners,%20Size%20winSize,%20Size%20zeroZone,%20TermCriteria%20criteria)), [drawChessboardCorners](https://docs.opencv.org/2.4/modules/calib3d/doc/camera_calibration_and_3d_reconstruction.html). After these functions we can calibrate the camera with the [calibrateCamera](https://docs.opencv.org/2.4/modules/calib3d/doc/camera_calibration_and_3d_reconstruction.html) function. The camera matrix, mtx, and distortion coefficient, dist, are later saved in numpy save files which contain multiple numpy arrays. These files are than accessible for all other codes that uses the same camera!

### calibrate_img_from_configfile.py
To test if the process went correctly, we made a test file for plotting the original and undistorted image. The calibrat_img_from_configfile.py loads the created matrices and one image and undistrots it. If the all these files have ran correctly, we can proceed determining the filter values for the scrip **_post_processing_v2.py_**.

### filter_calibration.py
The filter_calibration.py script is used to find the filter values for the **_post_processing_v2.py_** script. These filter values are used for the Bilateral filter and the Canny edge detection. More info about this subject can be found in the **_wiki image processing_**. The file will show the following images:

![](https://github.com/RoboHubEindhoven/suii_image_processing/blob/master/images/filter2.png)

Here you can see the slide bars underneath the images. With sliding these you can change the filter setting and directly see the results! This is really useful for fine tuning the filter values. The determined values are later added to the **_post_processing_v2.py_**.






