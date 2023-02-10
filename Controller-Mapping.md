# Variable Definitions

## sensitivity

```c++
int sensitivity
```
 
Should be named deadzone because that's what it acts like.

## mainController

```c++
vex::controller mainController
``` 

definitition of the controller.

# Function Definitions

## axisCheck

```c++
bool axisCheck(int threshold, vex::controller::axis axis){...}
```

This function here takes in a threshold value and an vex controller joystick axis. It checks if the axis position is greater than the postive threshold value or less than the negative threshold value. if that is so it returns true, if not it returns false.

---

full definitions and values in [contoller-mapping.cpp](https://github.com/Singhzing-kid1/Fresh-Soup/blob/main/blueAlliance/src/controller-mapping.cpp)