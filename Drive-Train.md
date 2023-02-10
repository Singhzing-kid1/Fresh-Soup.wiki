# Variable Definiton

## maxSpeed

```c++
int maxSpeed
```
sets the maximum speed that the motors can go.

## motor 1-6

```c++
vex::motor motor1 // 2, 3, 4, 5, & 6 are also defined
```
Drive train motor definitions.
All the motors are have 6:1 gearboxes in them.
motors 4, 5, and 6 run in reverse.

## leftMotors

```c++
vex::motor_group leftMotors
```
groups motors 1, 2, and 3.

## rightMotors

```c++
vex::motor_group rightMotors
```
groups motors 4, 5, and 6.

# Function Definition

## leftDrive

```c++
void leftDrive(double speed){...}
```
takes in a double for speed and moves the motors in the `leftMotors` motor group by that speed.

## rightDrive

```c++
void rightDrive(double speed){...}
```
takes in a double for speed and move the motors in the `rightMotors` motor group by that speed.

---

full definitions and values in [drive-train.cpp](https://github.com/Singhzing-kid1/Fresh-Soup/blob/main/blueAlliance/src/drive-train.cpp)


