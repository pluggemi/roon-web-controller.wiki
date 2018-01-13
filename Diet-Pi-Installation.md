# Diet Pi walkthrough

This is intended to be an installation walkthrough to install the Roon Web Controller on a Diet Pi based Single Board Computer (SBC) such as a Raspberry Pi, Odroid, or Asus Tinkerboard.

## Assumptions:
### Global
1. Install should be a minimal as possible

### Server
1. The Node.js instance for Roon Web Controller starts on system boot
1. The Node.js instance does **NOT** run as root!

### Client
1. Chromium runs in full screen kiosk mode without a mouse cursor at system boot
1. Chromium does **NOT** run as root!
1. Chromium points to the server

### Roon Bridge
1. The Roon Bridge software starts at system boot

## Diet Pi prep
1. Download and install Diet Pi from http://dietpi.com/

**NOTE:** When using the Raspberry Pi touchscreen, your display may be upside down depending on your mounting hardware. This can be corrected in the DietPi-Config tool by going to: Display Options -> Rotation (LCD)

2. Log in using the provided username and password (default is root / dietpi).  On the inital login, this will automatically start a configuration utility.

1. Accept the GPL license notification.  Assuming you have network connectivity, this will run a connection test.
1. Assuming the connection test passes, this will being an automatic update of the system which may prompt for a reboot.  Go ahead and let it reboot.

1. Log back in with the provided username and password. This will automatically resume the configuration utility.
1. Accept the GPL license notification. This will show the DietPi software utility.


If this will be a Roon Web Controller server, then you will need to install **Node.js** and **git**
* Software Additional -> Node.js (listed under Shared Libraries)
* Software Additional -> Git Client (listed under Development / Programming)

If this will be a Roon Web Controller client, then you just need to install **Chromium**
* Software Optimized -> Chromium  (listed under Desktop)


If this will be a Roon end point, then you need to install **Roon Bridge** and configure your sound card
* Software Optimized -> Roon Bridge  (listed under Media Systems)


Start software install

## Server configuration
Install Roon Web Controller
1. As the ```dietpi``` user
1. Fetch the software:
```
git clone https://github.com/pluggemi/roon-web-controller.git
```
1. Ensure the correct location
```
cd roon-web-controller
pwd
```
1. The output of ```pwd``` should be ```/home/dietpi/roon-web-controller```

1. Install the software dependencies
```
npm install
```

To configure the Node.js instance to run at startup, we will use a custom systemd unit file
1. As the ```root`` user go to the systemd directory
```
cd /lib/systemd/system
```
1. Using either ```nano```, ```vi``` or other text editor, create the unit file
```
vi roon-web-controller.service
```
1. Paste this as the content - note that this is specific to these instructions
```
[Unit]
Description=NodeJS app - Roon Web Controller
After=network.target

[Service]
User=dietpi
WorkingDirectory=/home/dietpi/roon-web-controller
ExecStart=/usr/local/bin/node app.js

[Install]
WantedBy=multi-user.target
```
1. Save and exit the text editor
1. Refresh systemd:
```
systemctl daemon-reload
```
1. Enable and start Roon Web Controller:
```
systemctl enable --now roon-web-controller.service
```

1. At this point, the extension is running.  On an existing Roon client, go to "Settings" then "Extensions". Click "Enable" beside "Web Controller".

1. To access the extension, open a web browser to your server at either "http://localhost:8080" or "http://(IP of Device):8080".


You can monitor the output of this application using ```journalctl```.

To show the application output: ```sudo journalctl -u roon-web-controller```

To follow the application output: ```sudo journalctl -f -u roon-web-controller```


## Client configuration
When Dietpi is configured to run Chromium as startup, it runs it as ```root```, shows the mouse cursor, and does not use full screen kiosk mode.  To address the assumptions above, we are going to leave Dietpi in the default "Console Manual Login (default)" configuration.
1. As the ```root``` user, run ```dietpi-autostart```
1. Ensure that "Console Manual Login (default)" is Settings

To give the ability to run full screen without a mouse cursor, we need to install some software that is not listed in the ```Dietpi Software``` tool.
1. As the ```root``` user
1. Ensure you are running the latest software package list:
```
apt-get update
```
1. Install the "matchbox-window-manager"
```
apt-get install matchbox-window-manager
```

To customize how Chromium starts up, we will use a custom script.
1. As the ```dietpi``` user
1. Create and go into the directory where the script will be located
```
mkdir bin
cd bin
pwd
```
1. The output of ```pwd``` should be ```/home/dietpi/bin```
1. Using either ```nano```, ```vi``` or other text editor, create the custom script
```
vi gui.sh
```
1. The contents of the script should be this:
```
#!/bin/bash
#######################################
#
# Start up script for running the
# Chromium web browser full screen
#
#######################################

# Set the X display
export DISPLAY=":0"

# tune the screen blanking time - time in seconds (standby, suspend, off)
# All numbers are time in seconds
# default value
# xset dpms 600 600 600 &
# 1 minute blank time
xset dpms 60 60 60 &

# start the window manager without titlebar and without a mouse cursor
/usr/bin/matchbox-window-manager -use_titlebar no -use_cursor no &

# start the window manager without titlebar and with a mouse cursor
#/usr/bin/matchbox-window-manager -use_titlebar no -use_cursor yes &

# start full screen web app
# change the URL if Roon Web Controller is running on a different system
/usr/bin/chromium-browser --kiosk http://localhost:8080

```

1. Save and exit the file
1. Ensure that the script is executable
```
chmod +x gui.sh
```

Now that the script is created, we want it to start automatically at system boot.
1. As the ```root`` user go to the systemd directory
```
cd /lib/systemd/system
```
1. Using either ```nano```, ```vi``` or other text editor, create the unit file
```
vi gui.service
```

1. Paste this as the content - note that this is specific to these instructions
```
[Unit]
Description = Starts Xorg as defined in /home/dietpi/bin/gui.sh
After = systemd-user-sessions.service network.target
Conflicts=getty@tty7.service

[Service]
User = dietpi
Group = dietpi
PAMName=login
Type = simple
TTYPath=/dev/tty7
ExecStart = /usr/bin/xinit /usr/bin/dbus-launch --exit-with-session /home/dietpi/bin/gui.sh -- :0 -nolisten tcp vt7
Restart = always
StandardInput = tty

[Install]
WantedBy = multi-user.target

```
1. Save and exit the text editor
1. Refresh systemd:
```
systemctl daemon-reload
```
1. Enable and start Chromium:
```
systemctl enable --now gui.service
```


## Roon Bridge configuration
Log in as ```root``` and run ```dietpi-config```.  Go to the "Audio Options" section to configure your soundcard.  Changes here will require a reboot to go into effect.

Once configured, log back in as ```root``` and run the following command:

```systemctl enable --now roonbridge```

This will enable Roon Bridge to start automatically on system boot and will start it immediately.

At this point, you can go to a Roon client to enable and configure the endpoint.


