# What tasks need to happen for recognition?

# Status
_Navdeep_ has been working on CMake
_Christo_ has been working on center of contour, speed is reduced by a bit and accuracy is increased a lot - this is with scalling - reducing the resolution / area of interest can more than double fps
* only looking at area of interest, but could we scale only area of interest? or not scale at all and only look at area of interest?

# Follow up:
* D-TOOL: Training image creation tool: modify tool to
  * select three categories: **left lane marker**, **right lane marker**, **negative**
  * select only from area of interest
* Create Rule-sets for 
  * positive: only select squares with lane marking fully in the square, or at least a majority in the square
  * negative: select squares that are clearly not a lane - not anything like a lane
  * Rule-sets
    * select markings of lane vehicle is in
    * select markings of lane vehicle is in, but exclude dashed markings
    * select markings of lane vehicle is in and other lane markings
    * select only marking that are super clear, nothing like an edge case
    * select as many marking as possible, including squares like edge cases
  * each data set would be put into its own folder to be kept separate
* lane marking history and extrapolation
* loops to run recognition and PID
* maybe create tool / modify tool to output strips?

# Specificaitons
Shoot for minimum of 10Hz - esp need to get some numbers on raspberry pi
0,0 is is top,left

# Follow-ups 2
1. (Derek) D-TOOL
  * (Derek) Configurable area of interest and three classes (left, right, negative)
  * (Cristo) provide coordinates for area of interest
1. (Navdeep) Lane history and predicted lane area (and Kalman filtering?)
  * provide PID with point of lane markings intersection - i.e. center of lane at top of area of interest
  * discard if angle of lane is too large
1. (Derek) Start D-Simulator
1. (Matt) CMake changes for RPi (get new libs from Navdeep)
1. (Christo) Separate out Classification tool - just hard code folder paths
  * input three folders: left, right, negative image folders
  * output two *.xml files: left, right
  * run this tool after creating the training data set - stored in GIT (unique naming so we can have many files)
1. (Christo) create cfg file for input data (paths of xml files for now)
1. (Christo) optimize current image processing code
1. (Derek) logical grouping of detected SVM hits (lane marking points)
1. (Patrick) update PID to handle more data, more versitile about incomming data
