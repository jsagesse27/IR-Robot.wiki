##Schematic 

[[https://github.com/jsagesse27/IR-Robot/blob/master/thumbnail20161114-20114-u25dty.png]]

https://www.amazon.com/Emgreat%C2%AE-Chassis-Encoder-wheels-Battery/dp/B00GLO5SMY 

##3D model
[[https://github.com/jsagesse27/IR-Robot/blob/master/Robot%20chasis.stl]]
[[https://github.com/jsagesse27/IR-Robot/blob/master/Robot%20Shield.stl]]

##Prototype
[[https://github.com/jsagesse27/IR-Robot/blob/master/IMG_1900.JPG]]

[[https://github.com/jsagesse27/IR-Robot/blob/master/IMG_1901.JPG]]

##Psuedo Code

**void setup()** {
  // intialize all components(IR sensor, servo, etc)

}

**void loop()** {
  // press the push button to activate the program 
  
  // set the IR sensor to detect if an object is (x) in/ft away 

  //if no objects in the way, the servo will activate at full speed forward

  //if there is an object in the way, tell  the servo to go in reverse (x) in/ft

  //once it reverse , make the servo randomly turn left or right

  //loop back to the IR sensing for objects (this should be set in the begining so the sensor is always searching for objects in it's path)

  //if no objects in the way the servo ma go forward, if there is an object the servo wll do a full 180 (so it can face the opposite direction)

  //check for objects in the way again, if none go forward

  //if at this point there's still objects in the way, stop the servo and emit a tone from the speaker (optional, not important for project to functon)

  //if the button is pushed stop the program
}

##Final
[[https://github.com/jsagesse27/IR-Robot/blob/master/Chasis.stl]]

[[https://github.com/jsagesse27/IR-Robot/blob/master/IMG_1903.JPG]]