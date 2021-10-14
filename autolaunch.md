You may want something to launch automatically on boot. The Raspberry Pi is a Linux system and has many different places you can use to configure things to launch on boot.

Some of the options:

* [`/etc/rc.local`](https://www.raspberrypi.org/documentation/linux/usage/rc-local.md)  - edit the file and add what you want before the `exit` line
* [`crontab`](https://www.raspberrypi.org/documentation/linux/usage/cron.md) - The root user can use the @reboot line to autolaunch something.
* [`systemd`](https://www.raspberrypi.org/documentation/linux/usage/systemd.md) - the proper way of launching and managing (stop, start, restart, status) a command.
* `/home/pi/.config/lxsession/LXDE-pi/autostart` - launch an app in the desktop environment.
  * append to end of the autostart lines like: `@lxterminal -e /home/pi/bin/launch_script.sh` to run a script in a terminal. 
* [`supervisord`](https://www.hagensieker.com/wordpress/2019/03/06/how-to-keep-rtl_433-alive-for-your-home-automation-using-supervisor/) example
