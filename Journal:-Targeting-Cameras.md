# Sunday, January 20, 2019
Some PixyCam2 specs:
* Resolution of 1296x976
* Effective ranges for targeting is (0,0) in upper-left to (315,207) in lower-right
* Horizontal field-of-view (FOV) is 60 degrees
* Vertical FOV is 40 degrees

# Monday, January 21, 2019
* Created a targeting map on paper for the PixyCam2 which outlines the max filed of view and markings at 10 and 20 degrees as well.
* Collected data of the dimensions of the bounding boxes from the PixyCam by using the targeting map.

# Wednesday, January 23, 2019
Worked on:
* De-bouncing and getting data only when the x coordinate changes by more than 10 so the output of the camera is readable.
* Trying to get the angle of the board from the POV of the camera by using the targeting map that was created on the 21st.
* Got the formula for the angle through the data that was collected on the 21st.

# Friday, January 25, 2019
* Formula for angle detection calibrated
* Made adjustment to camera positioning for optimal results
* Uploaded vision program to mini-robot
* Began sending data to network tables

# Saturday, February 2, 2019
* Switched to Microsoft Webcams instead of PixyCam for camera usage efficiency, thus we also switched to using the GRIP vision system
* Successfully built GRIP pipeline to detect retroreflective tape 
* Determined angles correctly
* Uploaded new data to network tables
