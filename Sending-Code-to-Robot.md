How to send code to the robot:

1. Connect the battery to the control hub
   * IMPORTANT!!! make sure the terminals line up properly or you will brick the control hub
2. Connect the control hub to the driver hub using WiFi. The light must turn green before it will work
   * pw: password22534
3. On the driver hub, configure the robot. 
   1. Hit the menu in the top right and then hit “Configure Robot”
   2. Either create a new configuration or edit an existing one.
   3. Select “Control Hub Portal”
   4. Select “Control Hub”
   5. Select the hardware you want to configure (“Motors” for example)
   6. Go to the port where the motor is plugged in, select the type of motor, and enter its name as it appears in your hardwareMap.get() method
   7. Enter each device that’s plugged in
4. Connect the driver hub to your computer via the USB-C port on the control hub and a USB port on your computer
   * I have had issues with the cable before. If you don’t see it on Android Studio, try a different cable
5. On Android Studio, select the REV control hub under the devices and run your code
