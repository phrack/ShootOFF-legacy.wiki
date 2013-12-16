ShootOFF can be configured by either the command line or GUI. In general, the following properties can be configured:

* <b>Shot Detection Rate:</b> the rate at which the shot detection algorithm will run in milliseconds. The rate must be an integer whose value is greater than 0. If the shot detection algorithm is run too quickly, multiple markers will be drawn for every pull of the trigger. If the shot detection rate is too low, some shots will not be detected. The correct rate is dependent on your trainer. The shot laser for a [SIRT Training Pistol](http://nextleveltraining.com/) will stay on as long the trigger is pressed. [LaserLyte](http://www.laserlyte.com/) claims their shot laser stays on for 100 ms for each pull of the trigger ([MisterOuchie](https://github.com/MisterOuchie) has reported that setting shot detection to 200-250 ms works best for his LaserLyte trainer). [Laser Ammo](http://www.laser-ammo.com/) leaves the shot laser on for 24 ms by default, 50 ms for the extra duration cap, and will configure any duration you request by reprogramming your cap. As a general rule of thumb, the shot detection rate should be the same as the duration of your shot laser. However, you will likely have to guess and check a few times to figure out a rate where one trigger pull results in one marker for your trainer. The shot detection rate defaults to 100 ms.
* <b>Laser Intensity Threshold:</b> the intensity threshold that is used in shot detection to filter out everything but the laser. Understanding how [shot detection](https://github.com/phrack/ShootOFF/wiki/How-Shot-Detection-Works) works may help you set the threshold. The threshold can be an integer from 0 to 255 and should be the highest value that still allows your shots to be detected. The default laser intensity threshold is 230.
* <b>Marker Radius:</b> the radius in pixels of the marker that is drawn over each shot that is detected. This value can range from 1 to 20. The default marker radius is 2 pixels.
* <b>Ignore Laser Color:</b> the color of the laser that ShootOFF should ignore when detecting shots. This value can be red, green, or none. ShootOFF does not ignore any laser color by default.

### GUI Configuration

To edit the options via the GUI click File -> Preferences.

![The shootoff preferences window.](http://i.imgur.com/2EfHlcg.png)

Clicking OK will update your settings for the current ShootOFF session and persist the changes across sessions. Clicking Cancel or closing the preferences window will discard any setting changes you made.

### Command Line Configuration

Preferences set on the command line are not persisted across ShootOFF sessions. If you want to persist setting changes, edit settings.conf or use the GUI configuration option.

There is an additional configuration option available on the command line that cannot be accessed from the GUI. From the command line you can turn on debug mode, which will print additional debug messages that may be helpful in troubleshooting problems and enables [click-to-shoot](https://github.com/phrack/ShootOFF/wiki/Testing-Virtual-Targets,-Tags,-and-Training-Protocols). 

Options:

* <b>Enable Debug Mode:</b> -d, --debug <br/> Example: ./shootoff.py -d <br/> Example: ./shootoff.py --debug
* <b>Shot Detection Rate:</b> -r, --detection-rate <br/> Example: ./shootoff.py -r 200 <br/> Example: ./shootoff.py --detection-rate 200
* <b>Laser Intensity Threshold:</b> -i, --laser-intensity <br/> Example: ./shootoff.py -i 230 <br/> Example: ./shootoff.py --laser-intensity 230
* <b>Marker Radius:</b> -m, --marker-radius <br/> Example: ./shootoff.py -m 5 <br/> Example: ./shootoff.py --marker-radius 5
* <b>Ignore Laser Color:</b> -c, --ignore-laser-color <br/> Example: ./shootoff.py -c red <br/> Example: ./shootoff.py --ignore-laser-color green

You can use any combination of the options you'd like. For example, the following command line will turn on debug mode, set the shot detection rate to 200 ms, peg the laser intensity threshold at 230, increase the marker radius to 5 pixels, and ignore red lasers:

./shootoff.py -d -r 200 --laser-intensity 230 -m 5 -c red