ShootOFF can be configured by either the command line or GUI. In general, the following properties can be configured:

* <b>Shot Detection Rate:</b> the rate at which the shot detection algorithm will run in milliseconds. The rate must be an integer whose value is greater than 0. If the shot detection algorithm is run too quickly, multiple markers will be drawn for every pull of the trigger. If the shot detection rate is too low, some shots will not be detected. The correct rate is dependent on your trainer. The shot laser for a [SIRT Training Pistol](http://nextleveltraining.com/) will stay on as long the trigger is pressed. [LaserLyte](http://www.laserlyte.com/) claims their shot laser stays on for 100 ms for each pull of the trigger. We do not currently have data from Laser Ammo. As a general rule of thumb, the shot detection rate should be the same as the duration of your shot laser. However, you will likely have to guess and check a few times to figure out a rate where one trigger pull results in one marker for your trainer.
* <b>Laser Intensity Threshold:</b> the intensity threshold that is used in shot detection to filter out everything but the laser. Understanding how [shot detection](https://github.com/phrack/ShootOFF/wiki/How-Shot-Detection-Works) works may help you set the threshold. The threshold can be an integer from 0 to 255 and should be the highest value that still allows your shots to be detected.
* <b>Marker Radius:</b> the radius in pixels of the marker that is drawn over each shot that is detected. This value can range from 1 to 20. The default marker radius is 2 pixels.

### GUI Configuration

Forthcoming...

### Command Line Configuration

There is an additional configuration option available on the command line that cannot be accessed from the GUI. From the command line you can turn on debug mode, which will print additional debug messages that may be helpful in troubleshooting problems. 

Options:

* <b>Enable Debug Mode:</b> -d, --debug <br/> Example: ./shootoff.py -d <br/> Example: ./shootoff.py --debug
* <b>Shot Detection Rate:</b> -r, --detection-rate <br/> Example: ./shootoff.py -r 200 <br/> Example: ./shootoff.py --detection-rate 200
* <b>Laser Intensity Threshold:</b> -i, --laser-intensity <br/> Example: ./shootoff.py -i 230 <br/> Example: ./shootoff.py --laser-intensity 230
* <b>Marker Radius:</b> -m, --marker-radius <br/> Example: ./shootoff.py -m 5 <br/> Example: ./shootoff.py --marker-radius 5

You can use any combination of the options you'd like. For example, the following command line will turn on debug mode, set the shot detection rate to 200 ms, peg the laser intensity threshold at 230, and increase the marker radius to 5 pixels:

./shootoff.py -d -r 200 --laser-intensity 230 -m 5