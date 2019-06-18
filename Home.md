# Introduction

Welcome to the suii_image_processing wiki!

In this wiki you will find information about how the codes of image_processing work and underlying information about the used vision solutions. This package can determine the orientation and rotation of an object.

_For installing this package please look into the_ [README](https://github.com/RoboHubEindhoven/suii_manipulation)

The camera used is an BlasterX Senz3D. Currently we are using a 2D vision solution for our robot Suii. We are starting to work on a 3D solution. This will be posted on GitHub when it is finished. We made a test file for testing if the BlasterX Senz3D works properly and can be found **_here_**.

The vision works as followed. First the system will be determine a region of interesd (ROI) around an object. This is a square drawn around the object. The ROI will be classified with a trained name. This is all done by using YOLO. More information about the YOLO solution is on **add wiki of mike**. The Second step is to determine the orientation and rotation. Image_processing will take care of that! As a result you will get something like the following picture:
![**fig 1:** vision_result](https://github.com/RoboHubEindhoven/suii_image_processing/blob/master/images/WhatsApp%20Image%202019-06-07%20at%2011.28.57%20AM.jpeg)
 

To learn more about our vision solution, you can read the following wiki's:
* YOLO
* image_processing explained
* camera_calibrating explained
* camera_accuracy_test explained






***
