
## WyzeCam

The WyzeCam are IOT cameras. Like other IoT things, they are not without [security concerns](https://thesecuritycameraguy.com/can-wyze-cameras-be-hacked-and-how-you-can-stop-them/) but they are cheap and twidled right they unlock the ability to do neat things like [facial recognition doorbells](https://www.tomshardware.com/how-to/facial-recognition-doorbell-raspberry-pi), [surveillance monitors](https://timleland.com/wyze-surveillance-monitor-using-raspberry-pi/), [person detecting doorbells](https://www.tomshardware.com/how-to/raspberry-pi-person-detecting-doorbell), and more.

To unlock those features you want them to be a [RTSP] source. This means installing [alternative firmware for RTSP](https://support.wyze.com/hc/en-us/articles/360026245231-Wyze-Cam-RTSP).
* Initial setup
  * Download the [Wyze app] on your smartphone or tablet.
  * Connect the device to a wifi network
  * 
* [install firmware](https://support.wyze.com/hc/en-us/articles/360026245231-Wyze-Cam-RTSP)
  * download the appropriate firmware zip
  * unzip firmware and rename to `demo.bin` 
  * put `demo.bin` on a microSD card root folder
  * unplug Wyze Cam and insert SD card
  * Hold the camera's Setup button while plugging in the USB cable and continue to hold the Setup button until the light turns solid blue (or actually yellow for me) for Wyze Cam v2 and Pan or purple for Wyze Cam v3.
  * release Setup button and wait 3-4 minutes for the camera to reboot and status light change.
* Check firmware update applied in WyzeApp
  * Connect to Camera -> Settings -> Device Info -> Firmware Version _(take note of the IP too)_
  * Enable RTSP in app: Camera -> Settings -> Advanced Settings -> RTSP Enable -> Create username/password on camera
    * Creates an rtsp://user:pass@ip/live URL


