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

###
login/password :  compost/collaps
`conda env export > environment.yml`

### webservice
starting cherrypy web application :
`python webctrl.py`
