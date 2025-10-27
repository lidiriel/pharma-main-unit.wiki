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
