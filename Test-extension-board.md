# Test extension board

If you have solder the any electronics by yourself,
it is important to check the solder and the possible short circuits before powering the extension board.
It may lead to irreversible damage on the Raspberry in case of short circuits.

## Set up

* Don't plug the Raspberry Pi
* Remove all the jumpers

## Test

1) Visual check of the all solder
2) Continuity test **on the input terminal block** between:
   * 5V and GND: should not be connected
   * 24V and GND: should not be connected
   * 5V and 24V: should not be connected
   * GND and GND: should be connected
3) Continuity test **on the sensors connectors (JST XH)** between:
   * 5V and GND: should not be connected
   * 3.3V and GND: should not be connected
   * 5V and 3.3V: should not be connected
3) Other continuity test between:
   * Input terminal block GND and sensors connector GND: should be connected
   * Input terminal block 5V and sensors connector 5V: should not be connected