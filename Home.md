Welcome to the pharma-main-unit wiki!

The light system is composed by : one main unit and two cross unit.
We use : 
* a RPi2 to control the main unit
* a arduino in each cross unit.

![schematics-v1 0](https://github.com/user-attachments/assets/c8945a1c-f40b-45c8-a0a7-f331ceaad0f1)

# Main unit

## Hardware



## Software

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

### configure main software

```
sudo apt-get update
sudo apt-get install git
git clone https://github.com/lidiriel/pharma-main-unit.git
conda env export > environment.yml
```

sudo apt install python3-pip



### webservice
starting cherrypy web application :
`python webctrl.py`
