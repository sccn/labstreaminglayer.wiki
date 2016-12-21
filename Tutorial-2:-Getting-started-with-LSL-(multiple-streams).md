In this tutorial you learn how to record from two streams simultaneously

For this tutorial you need  
* A Windows Computer with a microphone 
* MATLAB (for visualization and data import)
* The [LSL MATLAB Viewer](ftp://sccn.ucsd.edu/pub/software/LSL/Apps/) (for visualizing the stream)
* The [LSL MATLAB Importer](ftp://sccn.ucsd.edu/pub/software/LSL/Apps/) (for loading the data into MATLAB)
* The [LSL LabRecorder version 12.2b](ftp://sccn.ucsd.edu/pub/software/LSL/Apps/) (for data acquisition)
* The [LSL AudioCaptureWin App](ftp://sccn.ucsd.edu/pub/software/LSL/Apps/) (for streaming the microphone input)
* The [LSL Keyboard App](ftp://sccn.ucsd.edu/pub/software/LSL/Apps/) (for streaming key presses and releases)

The LSL App can be downloaded from the ftp as .zip files. 

***
* Start LabRecorder.exe
* Start AudioCaptureWin.exe
* Start Keyboard.exe

***

Now we conduct a little experiment in which we record button presses and microphone input
* Start a new recording in the LabRecorder: Click 'Start'
* Repeat the following steps for all letters on the middle row of the keyboard (from ‘a’ to ‘l’)
   1.	Press down the key on the keyboard
   2.	Pronounce the letter 
   3.	Release the key
* Stop the recording
* In MATLAB change to the directory of MATLAB Importer
    * Load the xdf file you just recorded: data=load_xdf(‘C:\yourfilepath\’)
    * The structure now contains two streams
    * Continuous signal of the audio stream (type 'audio')
    * Marker stream of the button presses (type 'marker')
    * Visualize the results (markers and audio)

The load_xdf function provides several advanced options for time synchronization, support for breaks in the data, as well as other defects (see help load_xdf). 

***
For EEGlab users there is and xdf import plugin. If you want to try you can change into the EEGlab folder /LSL-Workshop/eeglab14_6_5b/ eeglab14_6_5b. 
•	Start EEG lab
•	You can load the data either from the gui or the command line
o	EEG=pop_loadxdf(filepath,’streamtype’, ‘Audio’)
o	Specify in this case that the stream has the type ‘Audio’
o	With the option ‘exclude_markerstreams’ you can select to exclude some marker streams if needed
•	You now can use the standard functionality of EEGLab such as data visualization or  epoching

