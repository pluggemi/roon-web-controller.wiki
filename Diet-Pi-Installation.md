This is intended to be an installation walkthrough to install the Roon Web Controller on a Diet Pi Raspberry Pi connected to a Raspberry Pi touchscreen.

**Please Note:**  
This documentation is provided "as is", without warranty of any kind, express or implied. No endorsement is intended express or implied.

# Assumptions:
## Global
1. Install should be a minimal as possible

## Server
1. The Node.js instance for Roon Web Controller starts on system boot
1. The Node.js instance does **NOT** run as root!

## Client
1. Chromium runs in full screen kiosk mode without a mouse cursor at system boot
1. Chromium does **NOT** run as root!
1. Chromium points to the server

## Roon Bridge
1. The Roon Bridge software starts at system boot

# Diet Pi prep
1. Download and install Diet Pi from [http://dietpi.com/](http://dietpi.com/)
For a Raspberry Pi, the downloaded filename should be **DietPi_RPi-ARMv6-Stretch.7z**

2. Log in using the provided username and password (default is root / dietpi).  On the inital login, this will automatically start a configuration utility.

3. Accept the GPL license notification.  Assuming you have network connectivity, this will run a connection test.

4. Assuming the connection test passes, this will begin an automatic update of the system which may prompt for a reboot.  Go ahead and let it reboot.

5. Log back in with the provided username and password. This will automatically resume the configuration utility.

6. Accept the GPL license notification. This will show the DietPi software utility.

7. At this time, do not select any packages for installation. Use the "Install Software" option with nothing selected to get a minimal install of DietPi.

8. Log in as root and change the password for both `root` and the `dietpi` user

`passwd`

`passwd dietpi`


9. Get the IP address of the dietpi system:

`ip add`

10. On the device `eth0`, look for the line that says `Inet` for the IPv4 address or `Inet6` for the IPv6 address.

11. From your desktop, SSH to the dietpi system as the `dietpi` user using the password you set above.

Mac or Linux, open a terminal and run:

`ssh dietpi@(IP Address)`

Windows users can use [putty](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)

# General Prep
This covers some basic configuration of the dietpi system connected to a Raspberry Pi Touchscreen

## Console boot up
1. As `root`, run the autostart configuration

`dietpi-autostart`

2. Select `Console Manual Login (Default)`

Do **NOT** select "Chromium" - this runs Chromium as root.

Do **NOT** select any of the desktop options, this requires LightDM, which we will not be installing.

3. Save and exit.

## Display configuration
1. As `root`, run the hardware configuration

`dietpi-config`

2. Set the screen resolution to be optimized for the RPi Touchscreen

`Display Options -> Change Resolution -> RPi Touchscreen 800 x 480`

3. Set the screen rotation if your Touchscreen display is upside down

`Display Options -> Rotation (LCD) -> 180 degrees`

4. Set the GPU/RAM Memory Split

`Display Options -> GPU/RAM Memory Split -> Desktop 128MB GPU`

5. Save and exit.  Reboot when you are prompted.

# Roon Web Controller Server
This will configure your system to run the Roon Web Controller server software.

## Install Node.js and git
1. As `root`, run the software configuration

`dietpi-software`

2. Select Node.js and git

`Software Additional -> Node.js (listed under Shared Libraries)`

`Software Additional -> Git Client (listed under Development / Programming)`

3. Install the software, then exit

## Fetch the Roon Web Controller software
1. As the `dietpi` user, ensure you are in the home directory

`cd ~`

2. Use `git` to fetch the software

`git clone https://github.com/pluggemi/roon-web-controller.git`

3. Change directory into the fetched software and install the dependecies

`cd roon-web-controller`

`npm install`

## Configure Roon Web Controller to start at boot
1. As `root`, change to the directory containing the systemd unit files

`cd /lib/systemd/system`

2. Using a text editor, create a new unit file

`nano roon-web-controller.service`

3. Paste this as the content of the file:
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

4. Save and exit the text editor

5. Reload systemd so that it registers the new unit file

`systemctl daemon-reload`

6. Enable the unit file to start at boot time and start it immediately

```
systemctl enable roon-web-controller.service
systemctl start roon-web-controller.service
```

## Enable extension and log watching hints
At this point, the extension is running. On an Offical Roon client, go to "Settings" then "Extensions". Click "Enable" beside "Web Controller".

To access the extension, open a web browser to your server at either "http://localhost:8080" or "http://(IP of Device):8080".

You can monitor the output of this application using `journalctl`.

To show the application output: `sudo journalctl -u roon-web-controller`

To follow the application output: `sudo journalctl -f -u roon-web-controller`

## Updating the Roon Web Controller Software
1. As the `dietpi` user, ensure you are in the home directory

`cd ~`

2. Change directory into the installed software

`cd roon-web-controller`

3. Stop the current instance

`sudo systemctl stop roon-web-controller.service`

4. Use `git` to update the software

`git pull`

5. Use `npm` to install and update the dependecies

`npm install`

`npm update`

6. Start the updated instance

`sudo systemctl start roon-web-controller.service`



# Roon Web Controller Client
This will configure Chromium to be a Roon Web Controller client.

## User configuration
1. As the `dietpi` user, ensure you are in the home directory

`cd ~`

2. Create an X Session file

`nano .xsession`

3. Paste this as the content of the file:
```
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

# start the window manager - needed for the kiosk to fill the entire screen
/usr/bin/matchbox-window-manager &

# start full screen web app
# change the URL if Roon Web Controller is running on a different system
/usr/bin/chromium-browser --kiosk http://localhost:8080
```

4. Save and exit

## System configuration
1. As `root`, install the required software

`apt install xserver-xorg-video-fbdev xserver-xorg-input-libinput nodm fonts-noto matchbox-window-manager chromium-browser`

Note: It will look like the system is hung on "Processing triggers for fontconfig".  This will take a while and will finish on it's own.

2. When prompted, select `Yes` to enable `nodm`

3. Modify the configuration of `nodm`

`nano /etc/default/nodm`

Change:
`NODM_USER=root`

To:
`NODM_USER=dietpi`

Change:
`NODM_X_OPTIONS='-nolisten tcp'`

To:
`NODM_X_OPTIONS='-nolisten tcp -nocursor'`

4. Save and exit

5. Reboot into your kiosk mode browser!

`reboot`

# Roon Bridge configuration
This will configure the system to be a Roon music playback endpoint.

## Install the software
1. As `root`, run the software configuration

`dietpi-software`

2. Select Roon Bridge

`Software Optimized -> Roon Bridge  (listed under Media Systems)`

3. Install the software, then exit

4. Set Roon Bridge to run at boot time and start it immediately

```
systemctl enable roonbridge.service
systemctl start roonbridge.service
```

## Configure the soundcard
1. As `root`, run the hardware configuration

`dietpi-config`

2. Adjust your soundcard selection under `Audio Options`

3. Save and exit.  If prompted, reboot.

At this point, you can go to an Official Roon client to enable and configure the endpoint.
