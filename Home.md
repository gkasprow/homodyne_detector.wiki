This design is based on the paper of [Alex Lvovsky](https://www.sciencedirect.com/science/article/abs/pii/S0030401812008255)
The detector fits in standard Hammond enclosure
Dimensions:

Length – 125mm

Width – 57mm

Height – 26mm

![](https://github.com/gkasprow/homodyne_detector/blob/master/DOC/detector_front.jpg)

Power supply +/- 14..18V – pluggable terminal block 5.08mm. The connector can be unplugged without using the screwdriver.
The output is SMA, female, 50Ohm source terminated.

I added indicator of saturated amplifier. There are two LEDs  - one indicates too high, the second indicated too low voltage. LEDs are activated with switch. It will make debugging far easier and won’t generate light pollution in the lab. One turns the switch on. If one of LEDs is on, one needs to correct the offset with the screwdriver. The LED color indicates which direction one needs to turn.

On the sidewall, there are two M6 rivet nuts used for fixing the box to the optical table.
The front panel has two optical inputs, offset trimpot and 2 LEDs that indicate if offset needs to be trimmed.

![](https://github.com/gkasprow/homodyne_detector/blob/master/DOC/detector_rear.jpg)

The photodiodes are hidden below shield

![](https://raw.githubusercontent.com/gkasprow/homodyne_detector/master/DOC/detector_diodes.jpg)

The amplifier gain is 43.2 kOhm. We can correct it easily, the same with bandwidth – there is some margin.

In terms of electronics, I modified the original schematic. 
In the first stage, the 5k feedback resistor is not optimal in terms of noise. With such value, current noise dominates entire amplifier noise.
300R gives same noise contribution from voltage and current noise. Of course, we need to add more stages to provide same gain preserving the bandwidth.
With this approach, the total noise was reduced by factor of 10.

After modification, the wideband noise of the amplifier with diode equivalent schematic of 100M || 6pF gives max 2mV RMS of noise in entire bandwidth of 1GHz. I reduced the amplifier bandwidth to roughly 150MHz.
![](https://github.com/gkasprow/homodyne_detector/blob/master/DOC/noise.png)
