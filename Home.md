Welcome to the pharma-main-unit wiki!

The light system is composed by : one main unit and two cross unit.
We use : 
* a RPi2 to control the main unit
* a arduino in each cross unit.

![schematics-v1 0](https://github.com/user-attachments/assets/c8945a1c-f40b-45c8-a0a7-f331ceaad0f1)

# Main unit

## Hardware

We use an old RPI2 32 bits.

on the scene hardware can be poweroff quickly, so we had a UPS HAT (https://wiki.dfrobot.com/Raspberry_Pi_UPS_HAT_SKU_DFR0494)

### Input sound signal

for digitalize input sound signal we use an ADC board WM8782

### Shutdown automation with super caps

We use the solution proposed by [Anmelden](https://www.hackerspace-ffm.de/wiki/index.php?title=Spezial:Anmelden&returnto=Raspi+EDLC+UPS)

<img width="765" height="278" alt="image" src="https://github.com/user-attachments/assets/465a5b86-7c0d-4a13-900f-bbc004b8a089" />

A better solution can be based on TL431 and several transistor. Only for example not tested.

<img width="1351" height="737" alt="image" src="https://github.com/user-attachments/assets/e5992710-f494-44d5-aa62-a087fabba699" />


## Software

Limitations :

we can't use conda for virtual environment (because miniforge is not supported on 32bits)

there are several software :
* A shutdown script
* A web service for configure the system
* A Realtime process for managing the light show

The communication between webservice (cherrypy server) and the master process (InterfaceProcessor class) use linux socket. You can grep on ipc in the code (Inter Process Communication).
The web server can be access by another app via url.

**config/**
pharma.service, pharma-web.service : two systemd config file for started the service at the pi startup.
shutdown.service : for clean stop of the Rpi.
A python config file is available.  Config.py

**src/**
all python files
- webctrl.py : webserver python file



### first step
install raspbian on sdcard and configure :
`login/password :  compost/collaps`

### configure network 
with `nmtui` :
* RPI IP : 192.168.2.2
* gateway PC IP : 192.168.2.1
* DNS (Google) : 8.8.8.8

`sudo systemctl restart NetworkManager`

### enable ssh and i2c
```
sudo raspi-config
> interface > ssh > enable
> interface > i2c > enable
```
install i2c-tools package

### configure main software

```
sudo apt-get update
sudo apt-get install git vim python3-pip
git clone https://github.com/lidiriel/pharma-main-unit.git
```
install python packages :
* python3-smbus
* python3-serial
* python3-pyaudio
* python3-numpy
* python3-cherrypy3
* rpi.gpio-common

## Add overlay

get the overlay in the repository **.../config/i2s-generic-overlay.dts**

Generate dtbo and install it in **/boot/overlays/**
```
dtc -I dts -O dtb -o i2s-generic.dtbo i2s-generic-overlay.dts`
sudo cp i2s-generic.dtbo /boot/overlays/.
```

Activate I2S interface in the file **/boot/firmware/config.txt**
```
dtparam=i2s=on
dtparam=audio=on
dtoverlay=i2s-generic
```

## Alsa sound configuration

See the dedicated page.

## Python process configuration

See the file **.../src/Config.py** to set the correct configuration.


## Services

install masterservice :
```
sudo cp config/pharma.service /lib/systemd/system/
sudo systemctl enable pharma.service
sudo systemctl start pharma.service
```

install webservice :
```
sudo cp config/pharma-web.service /lib/systemd/system/
sudo systemctl enable pharma-web.service
sudo systemctl start pharma-web.service
```

install shutdown service :
```
sudo cp shutdown-button.service /lib/systemd/system/
sudo systemctl enable shutdown-button.service
sudo systemctl start shutdown-button.service
```
# If problem in startup

remove serial communication cmd line at boot to not interfer with RS485 adapter :

remove `console=serial0,115200` in file **/boot/firmware/cmdline.txt**

and 

```
systemctl stop serial-getty@ttyAMA0.service
systemctl disable serial-getty@ttyAMA0.service
```

# for restarting service
**sudo visudo**

```
compost ALL=NOPASSWD: /bin/systemctl restart pharma.service
compost ALL=NOPASSWD: /bin/systemctl restart pharma-web.service
```


# Developping
you can start cherrypy web application by :
`python webctrl.py`
