---
title: "4-DOF Hybrid Robotic Arm"
github: "https://github.com/jomyjoachim-blip/4dof-hybrid-robotic-arm-v1/tree/main"
description: "A 4-DOF robotic arm powered by ~20kg.cm and ~10kg.cm servos, controlled by an ESP32-S3 on a custom Power supply and channeling PCB. Features a hybrid switching between manual control and real-time AI camera tracking, with hollow 3D-printed links for clean cable routing. The main reason for building the project is to gradually be able to build a full scale humanoid robot, where this is the first part of it. "
created_at: "2026-11-25"
total_time: "3h 24m"
---

# November 25, 2026: Created the GitHub Repository, and created the repo folders.
<!-- fabricate:entry 3899 -->

Created the GitHub repo, and created the folders in it: (cad, pcb, firmware, images). 
Intialised a Fusion360 master design workspace, setup the material setiings and uploaded to GitHub.
Built a 6mm thick basepplate and side walls for the PCB housing at the Robotic arm's base area.

Timelapse: https://lapse.hackclub.com/timelapse/NjNwymo4FXAN

**Total time spent: 6m**

# November 26, 2026: Created the threaded holes.
<!-- fabricate:entry 3966 -->

Did some research on PETG, and edited the sketch.
Created the sketch for the bolt threads in the base design.

Timelapse: https://lapse.hackclub.com/timelapse/98Gnsg4sA8Hs

**Total time spent: 12m**

# November 27, 2026: Finished the Base's 3D model
<!-- fabricate:entry 4050 -->

Today on Day3, finished the 3D design of the Robotic arm's base. 
Added fillets wherever required, and checked the meassurements of everything.
Added the Base as a new component, to countinue developing the arm.

Timelapse: https://lapse.hackclub.com/timelapse/UkekYJ90FCYY

**Total time spent: 18m**

# November 28, 2026: Built the second dof joint.
<!-- fabricate:entry 4061 -->

Today, I built the top lid for the base. Also left the shaft-hole for the DS3218SSG servo, for the dof-1 base rotation.
Next, I built the second DOF joint for the RDS3218MG servo.
Also, corrected/added the meassurements to the needed meassures after some research.
lastly, added rigid joint to the base, and revolute to the dof-1.

![](https://fabricate.hackclub-assets.com/03fb88390e65c930ce768ad6ebbc46835d3c8f5cc1c216e93348537c6351b222/image-png/image.png)

Timelapse: https://lapse.hackclub.com/timelapse/p_742xr3JMV9

**Total time spent: 1h 24m**

# November 29, 2026: Made a control knob
<!-- fabricate:entry 4191 -->

Made a control knob using motion link, to control the joints in the digital simulation.
Made for an easy control, won't be there in the final print.

Timelapse: https://lapse.hackclub.com/timelapse/dlH3n2TmpF7k

**Total time spent: 12m**

# November 30, 2026: Added more fillets and a wall to prevent sliding.
<!-- fabricate:entry 4258 -->

Added more fillets to make the structure much stronger, and better.
Also added a wall to the bottom side of the Base_lid to prevent sliding, though they will be still fixed using m3 bolt.

Timelapse: https://lapse.hackclub.com/timelapse/l4108S5wNc6W

**Total time spent: 18m**

# December 1, 2026: Finalized the required servos.
<!-- fabricate:entry 4306 -->

Today, I finalized on which all servos to use. Also, upgraded to 6DOF instead of 4DOF.
Also saved the links of each servo needed, and downloaded the 3D model of each.
Servos Chosen:

1. DOF1-Base/Rotation: 60KG DS5160, single shaft
2. DOF2-Shoulder: 150KG RDS51150, dual shaft
3. DOF3-Elbow: 60KG RDS5160, dual shaft
4. DOF4-Pitch: 35KG RDS3235, dual shaft
5. DOF5-Roll: 20KG DS3218, single shaft
6. DOF6-Gripper: 15KG DS3115MG, single shaft

Also, chose METECH 12V 20Amp SMPS as the the Power Supply Unit.

Extras:
## Downloaded the 3D files of the SMPS and each servos.
## Added 2 more DOFs, making a total of 6DOF, added pitch and roll to the tip.

Timelapse: https://lapse.hackclub.com/timelapse/jQNLByNRJac6

**Total time spent: 54m**
