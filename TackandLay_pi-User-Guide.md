**What is the purpose of Tack and Layline Plugin?**

This plugin is intended to help sailors optimize their upwind and downwind tacks, speed and course to the next mark and to provide guidance when to tack "on the layline" for the mark. 

**What is a Layline?**

A Layline is an imaginary straight line (or bearing) extending from the next mark to indicate the optimum course a boat should be able to sail on the one tack in order to pass to the windward side of the mark. 

There is always a port layline and a starboard layline extending from the next mark. If a boat tacks onto the layline headed towards the next mark, it can just make the mark at the optimum pointing angle. If it goes beyond the layline, it's sailed too far or overstood the mark. The two laylines (coming from the next mark) form a cone in which a boat should normally stay.

Note: The computed layline is affected by wind shifts, however stream (or current) and any obstructions are not factored into the computation of a layline.

Note: If the next mark is to leeward, the fastest course is generally to tack downwind at an optimum angle, dependent on the polar diagram. In this case the laylines from the leeward mark would correspond to the optimum downwind tacking angle for the boat. 

**Windows Installation**

Download the plugin from the Opencpn.org download website (or Opencpn Beta File Thingie [OpenCPN Beta File Thingie](https://tgp-architects.com/files/) rguser rgpass First check the SHA258 for the file to be sure it is orginal. Also while you are on OpenCPN Beta File Thingie look under "Home/Polar Files/Polars" and download one or two polars for your use with the TackandLay_pi plugin. Also download the file Hartmut-Netherlands-Leg1.txt and Hartmut-Netherlands-Leg2.txt from the Nmea directory. Save these files to a directory you can access from Opencpn.

Then execute the tackandlay_pi.exe file and install into Opencpn4.2.0 or 4.2.1. Be sure that tackandlay_pi.dll landed in the proper opencpn/plugins folder (check the folder).

**Enable TnL_pi and set the Polar File to use under Preferences.**

From inside OpenCPN select Options > Plugins > Find the TnL plugin and "Enable" it. Then select "Preferences" and a file browser window will immediately pop up and prompt you for the location of the Polar file you wish to use (See 1st screenshot). 
![Options-Preference-Polar-File-Browse](http://www.cruisersforum.com/forums/attachment.php?attachmentid=121793&d=1459460319)

Select one of the polar files you downloaded. Once the polar file is selected the Polar graphic should appear in a window (see 2nd screenshot). Now hit "OK" in the Options menu to go back the the main program.
![Options-Preferences-Polar-Diagram](http://www.cruisersforum.com/forums/attachment.php?attachmentid=121794&d=1459460319)

**Nmea Data from Instruments is required for the plugin**

Make sure that your instrument data (Wind, GPS Cog/Sog, Speed thru the water and Heading) are being received by OpenCPN in the 0183Nmea Connection. Check this by going to  Options > Connections > Show Nmea. There should be a steady stream of sentences of these types. See the OpenCPN User Manual Options > Connections and your Instrument Manuals to resolve any problems with Nmea Data

**Start the Plugin from the Toolbar**

Now start the TnL plugin by clicking on the TnL toolbar icon. A graphic of the boat in a circle should pop up with an indicator for Wind (do not know if it is True or Apparent). Also the boat should show two laylines that are green or cyan or black at different times, along with a wind feather. (See the 3rd screenshot).
![Toolbar-TnL-Right-click-Set-Race-Mark](http://www.cruisersforum.com/forums/attachment.php?attachmentid=121795&d=1459460319)

**Set Race Mark**

Next "Set Race Mark" by hovering the mouse in an appropriate location, Right Click and select "Set Race Mark".
(See the 3rd screenshot for the popup menu). This Race mark can be reset in a different location using the same Right-Click selection.

**Testing Setup**

For testing purposes, you must install VDR_pi (Voyage Data Recorder/Player) and "play" a nmea file, to provide data if you are not providing an active stream of nmea boat data to OpenCPN. Install and enable VDR_pi and start the plugin by hitting the "Play" icon and selecting the Hartmut-Netherlands-Leg1.txt for example. Once the file is being played you should see Own boat moving (in the Netherlands-Merkermeer area) and a progress file being displayed. Speed up playing of the file with the speed slider. Check that there is a steady stream of nmea data recieved by OpenCPN by using Options > Connections > Show Nmea window. Next turn off the AIS data to simplify the screen, by selecting Menubar dropdown uncheck "Show AIS targets".


***


**Notes:** I have not figured out what data the plugin is using or what formulas, to create the laylines. On this machine the laylines seem to be closer together, however the wind always seems to be downwind with the nmea files I am using and I am not at all sure the laylines are acting correctly yet. However these are just improvements in the math that may be needed. For some reason on the other machine I was getting laylines that made more sense to me.

We also need to determine which data is being used. GPS or Speedo and Heading, True or Apparent Wind, etc. and exactly what the math should be.

Rick Gleason 

**Note**
Dominig has been improving Dave's plugin and it is now working for Windows users.
Thank you again.

This is a Beta, and there are still some things needed but on my machines when an appropriate VDR nmea file is played it is showing laylines. I am not yet sure if the math for the laylines is correct, as I need to find a nmea recording that has a boat tacking upwind. Also it would help greatly if the VDR_pi player controls were improved so that we could select where to start playing the file on the progress bar and be able to continue to select the start location...

Anyway, here is a first description of how to use the TackandLay_pi Plugin.
