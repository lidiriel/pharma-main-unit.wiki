```
compost@raspberrypi:~ $ arecord -l
**** List of CAPTURE Hardware Devices ****
card 1: ADCWM8782 [ADCWM8782], device 0: bcm2835-i2s-dir-hifi dir-hifi-0 [bcm2835-i2s-dir-hifi dir-hifi-0]
  Subdevices: 1/1
  Subdevice #0: subdevice #0
```

If that is all good try recording with :
```
arecord -D sysdefault:CARD=1 -c2 -f S32_LE -r 96000 --vumeter=stereo test.wav
```

or play directly into ouput jack
```
arecord -D plughw:1 -f S32_LE -c2 -r96000 | aplay
```

The python process use the alsa device name (by example adc_hw). See **.../src/Config.py**

In the config directory we have a asoundrc configuration file. This file is useful to adjust the sound level by software. The python process launch by pharma service use the "adc_sv" alsa device. Saving the file into /home/compost/.asoundrc. 
After you can type alsamixer, press F6 to select your I2S mic then F4 to set the recording volume and arrow up and down to adjust the volume

