# Cycle
1. The Robot Demands New Data from the Raspberry Pi
1. The Raspberry Pi scans the frame from the camera to find contours.
1. The Pi finds the largest contour and finds the coordinates of its center.
1. The Pi sends that data back to the Robot through Network Tables.
1. The robot waits to reanalyze the contours until the robot demands new data.
