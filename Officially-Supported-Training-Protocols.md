This page describes all of the training protocols maintained by Project ShootOFF. These protocols are installed by default with new installs of ShootOFF.

# Shoot for Score

Added in ShootOFF 1.0

Targets: Any target whose regions are annotated with points (e.g. SimpleBulleye_score, ISSF, IPSC, USPSA, etc.)

Description: Shoot for Score is intended to make practicing trigger control a more enjoyable experience. Print out a scored target, tape it to your wall, and add the corresponding [virtual target](https://github.com/phrack/ShootOFF/wiki/Adding-A-Virtual-Target). After turning on the protocol any shot that hits a scored region will add the corresponding number of points to the score for the detected laser color. Laser colors are scored separately to allow you to challenge a friend. Each shot is recored in the [shot timer](https://github.com/phrack/ShootOFF/wiki/Shot-Timer) with the number of points the shot earned you. Score totals are shown in the top left of the webcam feed.

# Random Shoot

Added in ShootOFF 1.0

Targets: Any target whose regions are annoted with subregion names (e.g. SimpleBullseye_five_small, IPSC, USPSA)

Description: Random Shoot is intended to help you practice quickly acquiring varying targets. This protocol is used with targets that have regions with distinct names. Print out one of the supported targets and tape it to your wall. Add the corresponding [virtual target](https://github.com/phrack/ShootOFF/wiki/Adding-A-Virtual-Target) before turning on the protocol. After the protocol is turned on with an approriate target, ShootOFF will call out a random string of subtargets. You must shoot these targets in the stated order. If you miss the target you are supposed to shoot, ShootOFF will repeat the name. After you finish with the current string, ShootOFF will generate another random string and you can go again.

# Timed Holster Drill

Added in ShootOFF 1.4: https://github.com/phrack/ShootOFF/issues/65

**Targets:** Any target or no target

**Description:** Timed Holster Drill is intended to help you practice quickly drawing a handgun and getting one or more shots off. Accuracy is not a factor in this protocol, thus no target is necessary. We do recommend that you print out a target and tape it to your wall to have something to shoot at. When you first start this protocol a window with the title "Delayed Start Interval" will appear. This window allows you to configure the range of times in which a beep can be produced to signal that you need to draw and shoot. After you hit OK on this window a period of 10 seconds will elapse with nothing happening. Use this time to position yourself in the room and get ready for the first beep. Note that 10 seconds can feel like a long time if you're already ready: be patient, it _is_ probably working. After 10 seconds has elapsed, ShootOFF will initiate the command, "Shooter, make ready!"; this is your signal that the first beep is about to occur. At this point ShootOFF will pick a random number between the min and max you set earlier and will wait that number of seconds before producing a beep. When the beep occurs, draw and fire. ShootOFF will immediately start another cycle, thus a beep could occur again in as little time as the min value you entered. It does not matter if you miss cycles, do not feel too rushed to reholster and go again. The length column in the [shot timer](https://github.com/phrack/ShootOFF/wiki/Shot-Timer) shows you the number of seconds that elapsed between the last beep and when the marked shot was detected. We recommend varying the number of shots you take during each cycle.

# Shoot Don't Shoot

Added in ShootOFF 2.1: https://github.com/phrack/ShootOFF/issues/109

Targets: None required, this protocol adds its own targets

Description: This protocol only works on the projector arena. It will randomly add between 0 and 3 shoot targets and 0 and 3 don't shoot targets. You have 10 seconds to shoot the targets with a bright red ring around them without shooting targets that have a dark red ring around them. Not hitting a shoot target in the provided amount of time counts against you, as does shooting a don't shoot target. After 10 seconds have elapsed, a new random set of targets is presented.