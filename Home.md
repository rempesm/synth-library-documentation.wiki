The video synthesis station is a powerful part of the library, but requires some background knowledge to use effectively.

Basics

Just as you can synthesize audio signals using analog and digital circuitry, you can do the same with video. There are various types of cables that carry video; for instance, HDMI, composite RCA and component video (Y, Pb, Pr). At the Synth Library's video station, we primarily rely on composite RCA cables, because they are a simple way to connect analog video devices to each other.

Equipment

Video Mixer

Like an audio mixer, this device can be used to mix various video signals together. You can send 4 different video inputs into the mixer, and mix between them using a variety of snazzy 80s FX.

Transitions:

Make sure the two video sources you want to mix are going into inputs A and B, or C and D, respectively. By default, the mixer is set up to transition between these two sets of inputs. Then, press the Fade / Dissolve button to set up the type of transition you want. Then, move the big crossfader (or T-bar) to do the transition at your own speed, or press the Play button to have the mixer do it for you.

Patch Bay

Like a modular synthesizer, this enables you to connect the various devices in many different ways. All of the devices in the video synth station are connected to the patch bay in the back. The jacks on the front are labeled with the name of the device they are connected to and whether it is an input or an output. The simplest possible patch would just be running out from one of the outs on the patch bay directly into the input on the front of the TV. The patch bay can also be used together with the video mixer to do more complex signal routing. It can also be used to route output from one device into another for processing-- for example, sending the output of the video camera into Lumen to add some effects.

Oscilloscope

An oscilloscope (scope) essentially visualizes electricity. The Leader LBO-xxx Dual Trace Oscilloscope can be hooked up to a variety of signals to produce geometric shapes and chaotic patterns.  Start by plugging the square/sine wave oscillators into the two front inputs of the scope and make sure it is in X/Y mode (all the way left). Applications on the Mac like the Vector Synthesis Pure Data Library and Oscistudio are great for more advanced signal processing.  Point the video camera at the oscilloscope and patch the camera out to different effects for processing.

Video Camera

This classic Sony Handycam is conveniently set up on a tripod so you can capture output from the oscilloscope or other screens and use it as an input to other devices. Of course, you can also use it as a source of live video pointed at whatever you like.

TV

Philips CRT (cathode ray tube, used for displaying your amazing creations!  We use an older CRT TV because it is less likely to lose sync (momentary black screen / no input) when feeding it really glitchy content.

Gieskes Oscillatoscope2b
This small white box produces red, green, and blue horizontal/vertical bands.  You can change the rate (how many bands), change the direction of each color band, and distort the synchronization between these bands (think moire patterns and flickering/wiggling).  There are CV / audio inputs (denoted by a  More info / demos at http://gieskes.nl/visual-equipment/?file=oscillatoscope2



Gieskes Schiele-Mixer2b
TBD

r_e_c_u_r
r_e_c_u_r is an open-source DIY video sampler and effects processor built with a Raspberry Pi and a numeric keypad (numpad). Basic commands:

Once you see the main menu (fig 1), you can press 1 on the numpad to load the first clip and then press -> to play it.  The clip in slot 1 will immediately start playing and looping over and over.

Load another clip:

Press 2 on the numpad and press ->.  r_e_c_u_r will immediately switch to playing the clip in slot 2 and loop it over and over.

Preview output on r_e_c_u_r:

Press FN+1.  The output from the composite out will now appear (very low frame rate so only a preview monitor).

Enable Shaders:

Press FN+2.  A GLSL shader has to be selected before this will work.  Navigate to c_o_n_j_u_r with the DSPLY button and choose a shader with the Square button.

Change shader parameters:

Every shader has 4 editable parameters.  Smoother more fluid changes can be done with MIDI or CV input.  See next section.



iMac w/ Lumen
The main purpose for including an iMac in the video synth setup is to run Lumen, a self-described "analog-style software video synthesizer." To Launch Lumen, find the power button on the back left of the iMac and turn it on, then double-click the Lumen icon on the desktop once the computer starts up. Once in Lumen, open the Patch menu and select Fullscreen -> VGA Display. This will ensure Lumen sends the video it generates to the patch bay, so we can use it in the mixer or other devices.

TODO: Add pictures (and video) where appropriate