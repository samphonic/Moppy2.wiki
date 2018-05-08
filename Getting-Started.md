These instructions will eventually receive a bit of beefing up, but in (very) short:
1. Connect Arduino to floppy drive ([this video](https://www.youtube.com/watch?v=w6tuMn5sPyM&t=21s) might help a bit, but make sure you have annotations turned on as some of the diagrams were wrong).
2. Upload Arduino Moppy.ino sketch to your Arduino (make sure you have the TimerOne library installed).  The first connected drive should play a startup tone when the Arduino resets!
3. Run MoppyControlGUI either by downloading the .jar file [from here](https://github.com/SammyIAm/Moppy2/releases), or by opening the MoppyControlGUI project in your favorite Gradle-supporting IDE (NetBeans with the Gradle plugins is what I'm using).
4. Connect to your COM/Serial port (the one with the Arduino connected to it), load up a MIDI file (preferably one of the sample ones), and hit play!
