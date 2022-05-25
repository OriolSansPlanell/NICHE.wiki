## **Chapter 1: The NICHE set-up**

### 1. **Components of set-up**  
The NICHE set-up is composed of 3 main components: the movement station, the imaging set-up and DAQ PC.

* **Movement station**: it is composed of 1 horizontal stage, 1 vertical stage and 1 rotary stage. The horizontal and vertical stages are moved by stepper motors and controlled by drivers (Microstep Driver-M6600) via an Arduino Mega2560, while the rotary stage is proprietary PI. There is a third vertical stage which regulates the focusing of the optical system of the camera controlled in the way of the horizontal and vertical sample movement stages.

* **Imaging set-up**: it is composed by a ZnS-LiF(Ag) scintillator for the neutron capture. The optic system is a 35 mm lens and a camera [ZWO 260MM Pro](https://www.astroshop.it/telecamere-astronomiche/zwo-fotocamera-asi-2600-mm-pro-mono/p,69615), with a self-cooling capability. 

* **DAQ PC**: the control and data acquisition system is implemented on a nearby LENOVO laptop controlled remotely via LAN. It runs a custom LabVIEW 2018 software which includes both the data acquisition and the motorized control routines.

### 2. **How to assemble 🔨 and connect**

![NICHE setup](https://user-images.githubusercontent.com/71374057/170279020-3b9d8835-bbc7-4676-90f7-f4ca82138515.png | width=100)


