## Welcome to the POZ wiki!

Why is it called POZ?  It's a project where I can experiment with code that I can use to determine a robot's **position**.  Hence, the name.

My development system:

* Mac OS X 10.11
* Python 2.7.10
* XCode installed
* PyCharm IDE
* OpenCV 2.4.10

The code provides methods for determining a robot's position in a room if it can find two landmarks with known height.  If the robot has a calibrated camera, it can use the pixel locations of the landmarks as seen in the camera image to determine the ground range and relative azimuth to each landmark.  Then it can triangulate with those two sightings to fix its azimuth with respect to one of the landmarks.  A few more conversions can provide its "world" position and direction.

In a real-world room, ceiling corners seem to be ideal places for landmarks.  Some unit tests are implemented which verify that the robot can calculate its position in a simulated room.  The simulated room has some right-angle corners as well as an alcove, oddball corner, and some other variations in landmark arrangement.

I still need to build the robot.
