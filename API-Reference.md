#Sensors
##Ball-Sensors
###Distance
|robot_ball_distance()           |
| -------------------------------|
|Returns the distance to the ball|
###Angle
|robot_ball_angle()                 |
| ----------------------------------|
|Returns the angle to the ball (deg)|
###Ball in Dribbler
|robot_ball_in_dribbler()                        |
| -----------------------------------------------|
|Returns a boolean if the ball is in the dribbler|
##Line-Sensors
|robot_line()                                              |
| ---------------------------------------------------------|
|Get the angle of the line under the robot (-1 if in field)|
##Distance
|robot_distance(direction)                                                  |
|---------------------------------------------------------------------------|
|Get the distance to the wall in the specified direction (Direction.LEFT...)|

#Actuators
##Move the robot
|move_robot(angle, speed)                                                      |
|------------------------------------------------------------------------------|
|Move the robot in the specified direction with a specified speed (-100 to 100)|
##Dribbler
|enable_dribbler(power)     |
|---------------------------|
|Enable/Disable the Dribbler|
##Shoot
|shoot()       |
|--------------|
|Shoot the ball|