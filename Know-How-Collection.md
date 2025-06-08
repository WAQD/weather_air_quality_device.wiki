# Know-How guides

## Software

### Set up firewall

    sudo apt install ufw
    sudo ufw default deny incoming
    sudo ufw default allow outgoing
    sudo ufw allow ssh
    # vnc
    sudo ufw allow 5900
    sudo ufw allow http
    sudo ufw allow https
    sudo ufw enable
    sudo ufw status verbose


### Disable Screen auto turnoff

    sudo apt-get install xscreensaver

### SplashScreen

Remove Rainbow Screen
Open “/boot/firmware/config.txt” as root.

sudo nano /boot/firmware/config.txt
Then add below line at the end of the file.

disable_splash=1

https://scribles.net/customizing-boot-up-screen-on-raspberry-pi/

consoleblank=1 logo.nologo quiet loglevel=1 vt.global_cursor_default=0 plymouth.ignore-serial-consoles splash fastboot noatime nodiratime noram

### Uninstall uneeded programs

sudo apt-get purge -y geany thonny debian-reference-en dillo firefox
sudo apt-get autoremove


## Hardware

### BME280 wiring

to correctly work, if SDO is wired to VDD, otherwise the device ID will be 76 and not 77

### Test I2C sensor:

    sudo i2cdetect -y 1

### CCS811

Slowdown baud rate with sudo nano /boot/firmware/config.txt

    dtparam=i2c_baudrate=10000

### Rotate touchscreen

    https://www.instructables.com/id/Rotate-Raspberry-Pi-Display-and-Touchscreen/

### Backlight for RpiTD

    https://forum-raspberrypi.de/forum/thread/33548-steuerung-des-offiziellen-7-touch-lcd-mit-rpi-backlight/

    SUBSYSTEM=="backlight",RUN+="/bin/chmod 666 /sys/class/backlight/%k/brightness /sys/class/backlight/%k/bl_power"

### Set up Waveshare display

https://www.waveshare.com/wiki/5inch_HDMI_LCD

    mkdir driver
    cd ./driver
    git clone https://github.com/waveshare/LCD-show.git
    cd LCD-show/
    chmod +x LCD5-show
    ./LCD5-show

### Set backlight on Waveshare b display

    gpio -g pwm 18 1024
    gpio -g mode 18 pwm #set the pin as PWM
    gpio pwmc 1000
    gpio -g pwm 18 X #change the brightness, X ranges 0~1024

In Python it causes screen flickering, presumably because performance.


### Add right click for touch

or use twofinger wirh https://www.raspberrypi.org/forums/viewtopic.php?t=138575

    sudo nano /etc/X11/xorg.conf

    Section "InputClass"
    Identifier "calibration"
    Driver "evdev"
    MatchProduct "FT5406 memory based driver"

    Option "EmulateThirdButton" "1"
    Option "EmulateThirdButtonTimeout" "750"
    Option "EmulateThirdButtonMoveThreshold" "30"

### Hide mouse cursor

#edit this file:
/usr/share/lightdm/lightdm.conf.d/01_debian.conf

...below are the contents of the '01_debian.conf' file, where I've added xserver-command=X -nocursor to the end

    # Debian specific defaults
    #
    # - use lightdm-greeter session greeter, points to the etc-alternatives managed
    # greeter
    # - hide users list by default, we don't want to expose them
    # - use Debian specific session wrapper, to gain support for
    # /etc/X11/Xsession.d scripts

    [Seat:*]
    greeter-session=lightdm-greeter
    greeter-hide-users=true
    session-wrapper=/etc/X11/Xsession
    xserver-command=X -nocursor

or

sudo apt-get install unclutter

### Set default audio device

https://www.raspberrypi-spy.co.uk/2019/06/using-a-usb-audio-device-with-the-raspberry-pi/
