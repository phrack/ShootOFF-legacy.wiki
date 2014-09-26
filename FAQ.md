### Does ShootOFF contain malware? Why does it close as soon as I try to run it?

The source code is availalble, thus you can look at it yourself and confirm it does not contain malware. Some Windows antivirus software packages falsely detect ShootOFF as being malware using a generic and overly aggressive heuristic due to the use of Pyinstaller:

http://www.pyinstaller.org/ticket/599

Some of these antivirus "solutions" will automatically terminate applications they detect as malware.

### Will ShootOFF work with my laser trainer?

ShootOFF is not intended to lock you into any specific hardware because [vendor lock-in](http://en.wikipedia.org/wiki/Vendor_lock-in) is gross. As a result, you should be able to use ShootOFF with any laser trainer where pulling the trigger makes a laser turn on, although you may need to do a bit of additional [configuration](https://github.com/phrack/ShootOFF/wiki/Configuration) to make shot detection work well with your trainer.

### How do I change the webcam feed resolution?

Right now you cannot change the resolution of the webcam feed because increasing the size of the feed has performance implications and because the resolutions supported by a specific webcam cannot currently be enumerated in a cross-platform way. If you increase the resolution beyond the default ShootOFF prefers, the search space for a shot is larger because there are more pixels. This means that [shot detection](https://github.com/phrack/ShootOFF/wiki/How-Shot-Detection-Works) slows down because it has to look at more pixels to figure out where the shot was. The default resolution was chosen because it is extremely widely supported by webcams and it is a decent balance between performance and display size. There are three possibilities for changing the resolution:

1. We could make it configurable what resolution to use and leaving it to the user to figure it out. This has two downsides: there is not currently a cross-platform way to enumerate supported camera resolutions (e.g. we may be able to do it well on say, Linux, but it wouldn't work on Windows and Mac, same for any other combo) and some users may not realize why ShootOFF is performing slower at higher resolutions. The latter can be worked around in several ways, the inability to enumerate resolutions is the bigger deal. It may make sense to only allow the resolution to be configured by the terminal as people who use the terminal are likely to be more technical and can enumerate the supported resolutions for their webcam themselves.

1. Use a smaller resolution for shot detection, but display a larger resolution. This eliminates the performance issue, and translating from the smaller frame to the larger one to place shot indicators wouldn't be too hard. Unfortunately, there is still the problem that there is no cross-platform way to figure out what resolutions are supported by the camera. Again, the default is what it is because it's supported by basically every camera. This could be combined with 1. 

1. The default resolution can be changed in the code by opening up shootoff.py and searching for: self._cv.set(cv2.cv.CV_CAP_PROP_FRAME_WIDTH, 640). The resolution can be changed there to anything your webcam supports. If you change the size to an unsupported resolution ShootOFF won't show a feed.

These kinds of camera issues are actually one of the reasons why all of the commercial [alternatives](https://github.com/phrack/ShootOFF/wiki/Alternative-Software) only support one platform.

### How do I save my feed as an image in a format other than EPS?

You must have [Ghostscript](http://www.ghostscript.com/download/gsdnld.html) installed and in your path to save your feed in a format other than EPS. With Ghostscript installed, you will be able to save the feed as a GIF, JPEG, or PNG in addition to EPS. Note that due to an oddity in the GUI toolkit we use, you must include the extension when naming the file on Windows.

### Will ShootOFF be ported to mobile?

OpenCV and Python are both supported fairly well on Android. It is likely that ShootOFF can be ported to Android by simply replacing the GUI with a mobile friendly version, but it's also possible that a few bugs will show up that effect only Android. Supporting other mobile platforms is harder. iOS does have OpenCV support and some support for Python, but it's harder to add additional Python modules to iOS (e.g. numpy). 

### I have an idea, can you implement it?

People have mentioned a lot of really cool ideas to us that have not made any version's roadmap because we are currently more interested in maturing the basic features of ShootOFF and in growing the user and contributor base. If you'd like to take a shot at implementing your idea, pull requests are always welcome and we're happy to help as long as you are seriously contributing. Here are examples of cool ideas we've received:

* Create a training protocol that simulates an Appleseed session.
* Use the edge detection algorithms available in OpenCV to automatically line up targets on the webcam feed and draw initial target regions in the target editor.
* Present additional diagnostic information to help a shooter with their trigger pull.
* Use speech-to-text to allow the user to call out common ShootOFF commands (e.g. reset).

### Your YouTube video(s) suck, why don't you make better ones?

The current contributors are more interested in writing code than making videos. If you can do better, we'd be happy to replace the videos on the channel with your submissions. We are happy to provide the video, scripts, and audio from existing videos as well. 