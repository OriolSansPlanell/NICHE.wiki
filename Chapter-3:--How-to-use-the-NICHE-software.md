Chapter 3:  How to use the NICHE software

The software is designed in a monkey-friendly way. The main screen shows 6 grey buttons on the top left, which are the main routines to be executed, aka: Snap and move, SNAP, TOMO, Focusing script, Set iteration number and Manual Save: 
1. Snap and move: The arduino system will alternate with the camera to take a radiography and move the sample throughout the XY axis. The moving pattern will be determined by the "Positions_for_acquisition.txt" file placed in the same folder as the rest of the program. The file is composed of a 2D array of 2xn, being n the number of absolute positions (in mm) to move the sample to, and 2 the horizontal and vertical axis respectively.

2. SNAP: It takes a single picture using the camera with the name set in the "Name setting" dark blue window at the top right and the Photo-number present at the "Status" dark green window at the top centre. The file will be saved and the data from all the set-up will be registered at the Logbook. 

3. TOMO: The tomography is automated coordinating both the camera and the PI rotary stage. The number of projections is set at the "Tomo setting" red window at the top-right of the screen. It is possible to set the starting angle (in degrees). The exposure time for each projection is set by the Camera program, in the Exposure Time (s) control variable. The files are saved consecutively following the same procedure as in point 2. The "Tomo clock" follows a countdown in minutes for the ending of the tomography.

4. Focusing Script: DO. NOT. TOUCH. THAT.

5. Set Iteration Number: It ... wait for it ... sets the iteration number. It reads the "Set photo number" in the "name setting" dark blue window and stores it.

6. Manual Save: Registers on the Logbook file the current status of all the hardware present in the system.