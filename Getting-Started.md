ShootOFF started with the premise that laser dry fire training can be enhanced by using a commodity webcam attached to a computer to detect shots. It has since grown to support precise shot detection on targets and non-trivial training protocols. 

### Installation

If a package is available for your operating system, you will find it under releases: https://github.com/phrack/ShootOFF/releases. Download the latest version for your operating system, unzip it, and run the executable.

For users of operating systems where a package is not available and anyone else who doesn't want to use a package, you may install ShootOFF from source. To prepare your system to run ShootOFF, follow the instructions for your operating system found here: https://github.com/phrack/ShootOFF/blob/master/INSTALL. There are two reasonable options for obtaining the source code:

* Clone the git repository: git clone https://github.com/phrack/ShootOFF.git. This is a nice option because it will get you the absolutely latest version of the code, but it may not be entirely stable. Updating with this option is as easy as running: git pull.
* Under releases, click "Source Zip" on the latest version for any operating system. The source code is the same for every system. This will give you a snapshot of the source code that was made at the time of the release. 

### Your First Training Session

1. Enter the folder called "targets" in your ShootOFF directory. Select SimpleBullseye_score.png, open it, and print it using your printer.
1. Tape your printed target to your wall. Ensure the target is flat by using a piece of tape on each corner.
1. Point your webcam squarely at the target you taped to the wall. If the camera is not square with the paper target, shapes on the target may be distorted which can decrease the precision of shot detection on targets. See [Webcam Placement](https://github.com/phrack/ShootOFF/wiki/Webcam-Placement) for additional information.
1. Ensure your webcam is connected to your computer and functioning, then run ShootOFF. When ShootOFF starts, you will see a feed from your webcam on ShootOFF's main window. Now is a good time to make additional adjustments to your webcam if necessary.
1. On ShootOFF's menu bar, select "Targets" then "Add" and finally click "SimpleBullseye_score". This will add a virtual target to your webcam feed that matches the target you have taped to the wall. Click the virtual target and use the arrow keys on your keyboard to move the virtual target over the paper target on your webcam feed. You can resize the virtual target by holding shift while hitting the arrow keys. See [Adding a Virtual Target](https://github.com/phrack/ShootOFF/wiki/Adding-A-Virtual-Target) for additional information.
1. Turn on a training protocol appropriate for this target by selecting "Training" on the menu bar then "Shoot for Score". Now, shots that land on a region of the paper target that have a score will be precisely detected and the point value assigned the region will be added to your overall score. Your score will be displayed on the top left the webcam feed. You can clear all shot markers and reset the current training protocol by clicking the "Reset" button. This will reset your score to 0 when using Shoot for Score.

You are not obligated to use a paper target or even to turn on a training protocol. As soon as ShootOFF starts running, it will immediately start detecting shots and will mark on the webcam feed any shot that it detects.