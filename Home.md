## Welcome to the POZ wiki!

Why is it called POZ?  It's a project where I can experiment with code that I can use to determine a robot's **position**.  Hence, the name.

My development system:

* Mac OS X Yosemite 10.11
* Python 2.7.10
* XCode installed
* PyCharm IDE
* OpenCV 2.4.10

The code provides methods for determining a robot's position in a room if it can find two landmarks with known height.  If the robot has a calibrated camera, it can use the pixel locations of the landmarks to determine the ground range and relative azimuth to each landmark.  Then it can triangulate with those two sightings to find its absolute azimuth to the landmark.  A few more conversions can provide its "world" position and direction.

Some unit tests are implemented which verify that the robot can calculate its position in a roughly rectangular simulated room.  In the real world, the ideal place for a landmark is a ceiling corner.  The simulated room in the tests has some ceiling corners as well as an alcove, oddball corner, and some other landmark variations.

I still need to build the robot.
