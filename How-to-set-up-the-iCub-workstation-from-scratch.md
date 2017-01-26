This wiki page describes the full procedure to properly set-up iCub from scratch.

# Start-up

 1. Unpack all machines and cables from the boxes.

 2. Connect the server, by means of the two LAN ports in the lower part of the front panel, as follows:
     - _within our labs_:
         - **EXT/External** LAN port to an **unlabeled** LAN port (which is an outbound connection to the internet network)
         - **INT/Internal** LAN port to a **local** LAN port (which connects to our local network)
         - **pc104** LAN cable coming from the back of server (usually black colored) to a **local** LAN port

     - _outside our labs_:
         - **EXT/External** LAN port to any outbound connection to the internet network, if available
         - **INT/Internal** LAN port to any port of the switch
         - **pc104** LAN cable coming from the back of server (usually black colored) to any port of the switch

       ℹ️ It is worth noticing that, when outside our labs, the switch works in place of the **local** infrastructure available within our labs.

       ![INT/EXT LAN ports](https://github.com/robotology/robotology.github.io/blob/master/misc/icub_lan.jpg)

 3. Turn on the red switch at the back of the server.

 4. Take the "fault" stop button (emergency nuclear bomb-like red button) out of the back of the server and ensure it is not pressed (aka _faulted_).

 5. **Start the server**: gently press the very small black button located in the center of the server box once.

 6. Wait until the server is up and running: **it can take several minutes** to be ready to receive incoming connections.
**Do not despair!**

 7. Meanwhile the server is setting up, prepare the cube-shaped case Windows machine.
Plug the case to the monitor, keyboard, mouse and connect
     - _within our labs_:
         - the LAN port to a **local** LAN port

     - _outside our labs_:
         - the LAN port to the switch

 8. Once the connection are all settled, you can open a console and type `ping 10.0.0.1` to see whether the server is already up and running or not.
Once you receive `ping` responses from the server, _happily_ procede to the next step.

 9. Set-up the _two laptops_ and the _CUDA PC_ and, **prior starting them**, connect
     - _within our labs_:
         - their LAN port to a **local** LAN port

     - _outside our labs_:
         - their LAN port to the switch

 ⚠️ The CUDA PC has two LAN ports, use the one labeled ATM.

 10. Once everything is connected and running
     - check whether the two laptops mounted the shared folders from the server by typing `yarp` in a terminal.
In the case `yarp` is unavailable: check LAN connections; run `ping 10.0.0.1` to check client-server connections; run `mount -a`
     - check that icub-cuda is set-up by running `ssh icub-cuda` and then `yarp` in a terminal.
You can troubleshoot problems following the previous-mentioned steps.

 11. If the iCub is not mounted on the stand, lift iCub in the air on the scaffolding.

 12. Make sure the Motors and CPU switches are off.

 13. Connect the “umbilical cord to iCub” while power supply is off.  
 ![Umbilical cord](https://github.com/robotology/robotology.github.io/blob/master/misc/umbilical_cord.jpg)

 14. Turn on the pc-104 and iCub power supply triggering the switches on the server box.  
ℹ️ Voltages are around 13V and 40V for, respectively, pc-104 and motors.

 15. Turn on the **CPU** switch: this will start pc104. `ping` it until there is a response.  
![iCub switches](https://github.com/robotology/robotology.github.io/blob/master/misc/icub_switches.jpg)

 16. On one of the two laptops, usually the one labeled with the lower number, i.e. icub21 laptop for the icub21 and icub22 laptop pair, run
     - `icub-cluster.py` - Cluster manager, to start `yarprun` everywhere
         - Press the “_Run_” button: will start yarp server (if it freezes, you may need to put the admin password in the terminal). Make sure the green check mark in the little box appears.
         - Select the machines connected of the current iCub setup (if you followed this guide, they are the two laptops, say icub21 and icub22, and the CUDA, say icub-cuda).
         - Click “_Run selected_” (this does ssh and starts all local `yarpruns`).
         - The little box next to the PC name should be marked with a green check mark: all machines are now fully available!
         - Go to the Windows PC: click start -> all programs -> startup -> **yarprun_icub_win1.bat**
     - Leave the `icub-cluster.py` minimized, **don't close it**.

 17. Put the iCub into an upright start-up, symmetrical  position.

 18. Turn on **Motor** switch: always remember to wait ~30 seconds to let the boards to boot correctly.

 19. Start `yarpmanager` on the PC where `icub-cluster.py` is running.

 20. Use the _iCubStartup-noblades_ script in `yarpmanager` to start
     - `yarpLogger`
     - `yarprobotinterface`
     - The robot should be now in **home** position  
       ![iCub home position](https://github.com/robotology/robotology.github.io/blob/master/misc/icub_home.jpg)
         - If the robot does not start or it is not in home position:
             - look for errors in the logger
             - close, or kill, `yarprobotinterface`; turn off the **Motor** switch and repeat the startup procedure.
     - _Start the rest of the modules_. Wait some seconds before proceeding any further, give enough time to the modules to start and set up.

 21. If you need extra _basic_ modules, like tuning camera parameters, face expressions, etc., from `yarpmanager` run and connect all programs/ports contained the following scripts:
     - _Calib_cameras_ - run, connect
     - _Face_Expressions_ - run, connect
     - _Skin_Gui_All_ - run, connect, calibrate skin (binarization filter better off)

# Shutdown
☠️☠️☠️ **_Once the work is done, it is both a correct/professional way of working and a mark of respect to the other colleagues, to leave the iCub, and all the connected computers, in a good condition so that anyone coming next will not spend time cleaning and restoring the system._** ☠️☠️☠️

ℹ️_Should you have any problem/issue prohibiting you clean up the workstation, please give notice about it to someone._
⚠️_Should you find the workstation messed up, please report it to any superior._

 1. Close all your running modules.

 2. Close any extra module **except** `yarprobotinterface`.
 ℹ️ Note that, the _Calib_cameras_ and _Face_Expressions_ modules can be left up and running while iCub is in “standby” as they are independent from the `yarprobotinterface`.

 3. Close `yarprobotinterface`.

 4. If iCub was on his feet, lift it up.

 5. Check that the fault button is not pressed.

 6. Turn off the **Motor** switch, but _**not**_ the **CPU** one.

If you want to completely shutdown iCub to put it back in his crate, procede with the following steps.

 7. Close any remaining software running on local machines.

 8. On `icub-cluster.py`, select all the running computers then
     - "_Check all_";
     - "_Stop selected_", wait for the green check marks to disappear;
     - "_Stop_" button for the `yarpserver`.

 9. To shutdown the **pc104**, from the terminal of a PC, type
     - `ssh pc104`;
     - once connected, `sudo poweroff`.
     ⚠️ Wait some seconds before proceding any further. You can check whether there are flashing LEDs on the iCub or not to understand the shutdown status.

 10. Turn off the **CPU** switch.

 11. To shutdown the **icub-cuda**, from the terminal of a PC, type
     - `ssh icub-cuda`;
     - once connected, `sudo poweroff`.

 11. Shutdown the remaining PCs.

 12. Shutdown the server by gently press the power button once.
 ℹ️ It takes some time to turn off, but you will notice it when the fans will turn off.

 13. Turn off the power supplies.

 14. Unplug the umbilical cable.

 15. Unhook the iCub and with the help of 1/2 people place the robot back into the crate.

 11. Disconnect the network and replace PCs, monitor and extra things into their own boxes.


# What to do when iCub is not complete or some parts need to be disabled

The following steps cover the need of disabling robot parts from being loaded by the `yarprobotinterface`.

A (unfortunately) common case scenario is when a part of the robot brake, but you still can/need use the iCub for other tasks.

 1. Login into **pc104** using `ssh pc104`

 2. After login, type `yarp-config robot --list` to look for the _.ini_ files loaded by the `yarprobotinterface` (they are stuffed with parameters).

 3. Go to `./local/share/yarp/robots` directory path, then into proper robot folder (eg. _iCubGenova01_) and look for the file _yarprobotinterface.ini_. This files points to an _.xml_ file which contains the configuration paths for all the robot parts (eg. icub_all.xml).

 4. If the local config file does not exist, there is only the canonical in the build path, then create a local one using `yarp-config --import`.

 5. Copy the _.xml_ file with a descriptive name (e.g. icub_no_legs.xml) and **comment/remove** lines in it referring to _.xml_ files corresponding to the parts to be **disabled/enabled**.

 6. Modify the _yarprobotinterface.ini_ so that it will point to the new .xml file where the disabled parts have been commented.
     - You also need to modify applications according to the parts being disabled. As an example, the way that `gravityCompensator` and `wholeBodyDynamics` are launched is different if the iCub is run without legs: you need to add `--no_legs` to their argument list.

# Using the code you develop

The iCub platform uses [**icub-contrib-common**](https://github.com/robotology/icub-contrib-common) to make an hard separation between core programs running on the machine (e.g. programs under /usr/local/bin) and the one installed from users.

To prepare your code to be compiled and installed on iCub, follow this [wiki](https://wiki.icub.org/wiki/Simple_template_for_modules_in_contrib).
Users are allowed to have a personal **_temporary_** folder under `/home/tmp_YOURNAME` (e.g. `/home/tmp_claudio`).
You can then build your code in said temporary folder (via cmake and make toolchain) and install it.

⚠️ **Beware: User temporary folders are temporary!** They are not usually deleted at any given time, but during maintenence they may be wiped without any notice. Do not consider them as a reliable and safe place of any kind to store your work or ongoing process. Always make a copy of any saved data and push any change of your code to your remote repositories!

This will get your code in `/usr/local/src/robot/iCubContrib` folder, where bin, context, and application files can be found.
In particular in
 - `bin` you find the compiled executables
 - `share/ICUBcontrib/applications` you find the `yarpmanager` _.xml_ configuration files
 - `share/ICUBcontrib/contexts` you find the context of the applications
 - `share/ICUBcontrib/templates` you find the templates to create the `yarpmanager` configuration files