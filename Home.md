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



## Software

Limitations :

we can't use conda for virtual environment (because miniforge is not supported on 32bits)

there are several software :
* A shutdown script
* A web service for configure the system
* A Realtime process for managing the light show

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

In the config directory we have a asoundrc configuration file. This file is useful to adjust the sound level by software.
The python process launch by pharma service use the "adc_sv" alsa device.
Saving the file into **/home/compost/.asoundrc**. After you can type alsamixer, press F6 to select your I2S mic then F4 to set the recording volume and arrow up and down to adjust the volume


## Services

install webservice :
```
sudo cp webconfig.service /lib/systemd/system/
sudo systemctl enable webconfig.service
sudo systemctl start webconfig.service
```

install masterservice :
```
sudo cp pharma.service /lib/systemd/system/
sudo systemctl enable pharma.service
sudo systemctl start pharma.service
```

install shutdown service :
```
sudo cp shutdown-button.service /lib/systemd/system/
sudo systemctl enable shutdown-button.service
sudo systemctl start shutdown-button.service
```


# Developping
you can start cherrypy web application by :
`python webctrl.py`
