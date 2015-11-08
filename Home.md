## Welcome to the POZ Wiki!

Why is it called POZ?  It's a project where I can experiment with code that I can use to determine a robot's **position**.  Hence, the name.

My development system:

* Mac OS X 10.11
* Python 2.7.10
* XCode installed
* PyCharm IDE
* OpenCV 2.4.10

In a typical indoor environment, ceiling corners seem to be ideal places for landmarks.  They're usually at a standard height or can be surveyed easily with a tape measure.  A ceiling corner is also a location where several large-scale edges converge.  This may be helpful when trying to locate them automatically.  Physical markers that are easy to locate (e.g. a brightly colored square) could also be placed in the corners.

This code provides methods for determining a robot's position in a room if it can find two landmarks with known height.  If a robot has a calibrated camera, it can use the pixel location of a landmark as seen in the camera image to determine its ground range and relative azimuth to the landmark.  With two landmark sightings, it can triangulate to fix its azimuth with respect to one of the landmarks.  A few more conversions can provide its "world" position and direction.

Some unit tests are implemented which verify that the robot can calculate its position in a simulated room.  The simulated room has some right-angle corners as well as an alcove, oddball corner, and some other variations in the landmark arrangement.

![](https://github.com/mwgit00/poz/blob/master/docs/floor_plan.png)

### Coordinate System

The coordinate system is based on a robot with a camera pointing straight ahead.  The camera image plane is the **XY** plane.  X is the horizontal axis with positive values going to the right.  Y is the vertical axis with positive values going down.  This is typical for cameras where pixel (0, 0) is in the top left corner.  Staying consistent with this convention and applying the right-hand rule, the Z (depth) axis points away from the camera.

Based on the **XYZ** coordinate system described above, the robot's world position (its location on the "floor") is in the **XZ** plane.  In the floor diagram above, the lower left is position (0, 0).  Positive Z goes up and positive X goes to the right.  The blue dots are "fixed" landmarks with known world positions and orientations.  Red dots are landmarks that appear to the "left" of the fixed landmarks.  Green dots appear to the "right" of fixed landmarks.  The black spots are the two test positions.

A fixed landmark and either a left or right landmark can be used for triangulation.  The math is a little different depending on which side has the fixed landmark.  All landmarks are visible at some world azimuth from the two test positions.  The routine solves for that azimuth as well as the **XZ** positions.

### Future Development

I still need to build the robot.
