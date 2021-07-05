# Weather station instructions

1. When installing weather station, connect all sensors (anemometer, temperature) first
2. Then connect solar panel, and at the end battery. Make sure you insert both at the right orientation. **Failure to do so will damage the board ! **
3. Press reset button (this will restart the station). If you just connect all connectors station will send data after 40 measurements but if you press reset it will send data after 3 measurements.
4. Pay attention to LED to make sure station is operating correctly.
5. Make sure that enclosure is water resistant and solar panel is turned to south-ish.


## LED lights
**Solar** 
 - when the light is on it means the panel is charging battery. Simple right :)  
 
**Net**  
* blink every 1s  - module is connecting to network  
* blink every 5s - module is connected  

**Program**
* long blink (1s) - when board is restarted  
* fast double blink - after each anemometer measurements (default every 10s - when module is connected)  



