Chapter 3:  How to use the NICHE software

The software is designed in a monkey-friendly way. The main screen shows 6 grey buttons on the top left, which are the main routines to be executed, aka: Snap and move, SNAP, TOMO, Focusing script, Set iteration number and Manual Save: 
1. **Snap and move**: The arduino system will alternate with the camera to take a radiography and move the sample throughout the XY axis. The moving pattern will be determined by the "Positions_for_acquisition.txt" file placed in the same folder as the rest of the program. The file is composed of a 2D array of 2xn, being n the number of absolute positions (in mm) to move the sample to, and 2 the horizontal and vertical axis respectively.

2. **SNAP**: It takes a single picture using the camera with the name set in the "Name setting" dark blue window at the top right and the Photo-number present at the "Status" dark green window at the top centre. The file will be saved and the data from all the set-up will be registered at the Logbook. 

3. **TOMO**: The tomography is automated coordinating both the camera and the PI rotary stage. The number of projections is set at the "Tomo setting" red window at the top-right of the screen. It is possible to set the starting angle (in degrees). The exposure time for each projection is set by the Camera program, in the Exposure Time (s) control variable. The files are saved consecutively following the same procedure as in point 2. The "Tomo clock" follows a countdown in minutes for the ending of the tomography.

4. **Focusing Script**: DO. NOT. TOUCH. THAT.(*)

5. **Set Iteration Number**: It ... wait for it ... sets the iteration number. It reads the "Set photo number" in the "name setting" dark blue window and stores it.

6. **Manual Save**: Registers on the Logbook file the current status of all the hardware present in the system.

The system in set on 4 different windows, all accessible from the buttons placed at the centre-left of the screen, on top of the Tomo clock. The 4 windows are divied as follows: 
1. **PI**: The PI program is in charge of controlling the rotary stage. In this window it is important to first set the S/N number of the controller of the device. On the current version it is set to default to the Mercury controller used for the NICHE experiment. Unless the monkey operator changes the Mercury driver, this number shall not be touched. Overall the interface settings are not to be meddled with, while the dark blue panel allows the user to manually rotate the PI through the "move" command. The "positions values" control sets the target position for the PI. At the first start up, the motor will automatically look for its reference 0 position. The green box reads the current position the motor is at.

2. **Arduino**: The Arduino interface controls the 3 motors. Vertical, focus and horizontal respectively. The dark blue panel, as detailed before, contains the commands of the rourtine. Only one axis will move at a time and can be set in this panel. There are two ways to move the motors, absolute and relative. 
> * Through the Absolute Coordinates, the motor will move to a precise position.  
> * With the "Move of (mm)" control the user can set the distance a given motor shall move of. The sign in the control will set the direction. 

The system can handle the positions of the motors by itself, but certain conditions can require the user to manually determine the coordinates where the motors are present. The "Manual position (mm)" control at the lower right is used to manually input the 3 coordinates where the system is at. Once the number are set, the Arduino will register them through the command "set current values". The v(rps) sets the rotation speed of the motors and it is properly calibrated for the best efficiency and smoothness of movement. It is best to leave the value alone, set at 3.

3. **Camera**: The camera is the key point of the program. Through the dark blue window on the top left it is possible to manually command it and check the current camera status. There are several commands:
>  * Take a SNAP: It takes a SNAP with the name set on the "File name" control below the "Exposure Time" control.
> * Update Values: It sends the value of the Exposure Time (s) to the camera to set the time of exposure for the radiographies. The feedback is sent in microseconds and shown in the green square.
> * Change Cooler Status: It turns on and off the cooler and the anti-dew heater of the camera. The target temperature is roughly 10ºC, and the camera will send a feedback regarding the Cooling power in percentage.

The central panel shows the histogram of the image projected on the right. The image shown will be autoscaled in a nearby future. The progress bar below the image shows the progress of the acquisition of the image.

4. Logbook writer: Under development.

The **STOP** button will stop each sub-program following a safety routine. (*2)


(*) Upon pressing the button one of 3 things may have happened: a) Nothing (you lucky duck!), b) the focusing motor may have randomly moved and now the lens is deep inside the camera (not in a nice way), c) lights go out, you can hear thunder in the distance, cold sweat runs down your neck, you start seeing shadows moving around you. They can and will harm you. Run. 
(*2) Do not, under no circumstances, stop a program individually. There is no scenario in which this can be necessary. If the monkey user needs to choose between all life on Earth and stopping a single program, Earth will recover, let the program be.