# Software Setup:

 - **Visual Studion 2015** (Available through Jon Engle)
 - **git** https://git-scm.com/downloads
 - **TortoiseGit** https://tortoisegit.org/ (optional)
 - **CMake** https://cmake.org/
 - **OpenCV 3.3** http://opencv.org/
    - I loosely followed http://docs.opencv.org/master/d3/d52/tutorial_windows_install.html to install
       - I followed the 'Installation by Making Your Own Libraries from the Source Files', steps 1 through 5 and 7
    - Other notes:
       - add 'BUILD_opencv_world' to the CMake configuration options
       - and 'Set the OpenCV environment variable and add it to the systems path', 'setx -m ...' command needs to be run from within the admin console and look in the install directory
       - make sure to run both the Release and Debug buils, **then the install build** (it will put everything in a nice folder - that you'll still have to look for)
    - I loosely followed http://docs.opencv.org/master/d6/d8a/tutorial_windows_visual_studio_Opencv.html to create the first sample with VS2015
    - Also make sure sure set the environment variable OPENCV_DIR to the build output location of the install project.

# Project Setup

 - The VS2015 project should use the x64 platform, since we built the libraries for 64bit
 - On the project include <opencv2/core/core.hpp>, <opencv2/highgui/highgui.hpp> and "opencv2\imgproc\imgproc.hpp" (plus any other headers that will be needed)
 - On the Solution->Configuration Properties add the following:
    - C/C++->Genereal->Additional Include Directories: $(OPENCV_DIR)\..\opencv\build\include (or wherever they are)
    - Linker->General->Additional Library Directories: $(OPENCV_DIR)\lib\Debug
    - Linker->Input->Additional Dependencies: opencv_world320.lib for Release and opencv_world320d.lib for Debug
       - You'll need to list all libraries you use here
 - Don't forget to 'use namespace cv' or add 'cv::' before every function!!

# Hardware Setup:

 - TBD