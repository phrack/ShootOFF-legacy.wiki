Tags provide meaning to targets and target regions, which allow ShootOFF to do interesting things when a specific region is shot. At this time, all target wide tags are internal and set by the framework, however you can add as many tags as you'd like to target regions in the [Target Editor](https://github.com/phrack/ShootOFF/wiki/Creating-A-Virtual-Target). Tags can be broadly classified in one of two categories: training protocol tags and command tags.

###  Training Protocol Tags

Training protocol tags are used by training protocols to determine what should happen when a specific region is shot. You can add your own tags when making your own training protocol if you'd like, but you should re-use previously used tags if at all possible to keep tag semantics consistent. The following tags have been used in existing training protocols:

* points:integer_num_points (e.g. points:5) -- the Shoot for Score training protocol uses this tag to add the specified number of points to your overall score when you shoot a region with a points tag attached to it.
* subtarget:name (e.g. subtarget:bravo, subtarget:5, etc.) -- the Random Shoot training protocol uses this tag to determine which subtarget you shot. If you miss the region you are supposed to shoot, it repeats for you which subtarget you were supposed to hit.

Training protocol tags are only used if a training protocol is selected. You should [test](https://github.com/phrack/ShootOFF/wiki/Testing-Virtual-Targets,-Tags,-and-Training-Protocols) your training protocol to ensure it uses your tags as you intended.

### Command Tags

Command tags are in the form command:method_name(parameter1, ..., parameterN) where method_name is a framework method that will be called every single time the region is shot, even if a training protocol is not selected. The parenthesis are left off when there are no parameters accepted. The framework currently supports the following command tags:

* <b>reset</b>: performs the same operation as clicking the "Reset" button, which deletes all shot markers on the webcam feed and resets whatever training protocol is loaded. (Added in 1.0 -- change from clear_shots to reset in 1.5)
* <b>play_sound(sound_file)</b>: plays sound_file, a .wav file accessible to ShootOFF, over the user's speakers (e.g. play_sound(sounds/metal_clang.wav) ). (Added in 1.1)