LSL also provides the possibility to easily read in data streams with the programming language of your choice (almost). [Here](https://github.com/sccn/labstreaminglayer/wiki/ExampleCode.wiki) you can find example code on how to receive (and send) data for different programming languages (C, C++, Python, Java, C#, Matlab).

In this tutorial, you will learn how to receive a data stream and a marker stream in MATLAB,  and how to control data recording based on an event in the marker stream. 

For this tutorial you need  
* A Windows Computer with a microphone (For this tutorial you should reduce the sampling frequency of your audio interface. )
* MATLAB 
* The [LSL AudioCaptureWin App](ftp://sccn.ucsd.edu/pub/software/LSL/Apps/) (for streaming the microphone input)
* The [LSL Keyboard App](ftp://sccn.ucsd.edu/pub/software/LSL/Apps/) (for streaming key presses and releases)
You could use the LabRecorder for saving all data streams for an offline analysis of the data. 

The LSL App can be downloaded from the ftp as .zip files. 

***
* Start LabRecorder.exe
* Start AudioCaptureWin.exe; Press ‘Link’
* Start Keyboard.exe; Press ‘Link’

***
For receiving a data stream in MATLAB you: 
* Instantiate the library
* Look for the stream (in this example of type Audio)
* Create the inlet
* Get data from the inlet
```
%% instantiate the library
disp('Loading the library...');
lib = lsl_loadlib();

% resolve a stream...
disp('Resolving an EEG stream...');
result = {};
while isempty(result)
    result = lsl_resolve_byprop(lib,'type','Audio'); end

% create a new inlet
disp('Opening an inlet...');
inlet = lsl_inlet(result{1});

disp('Now receiving data...');
while true
    % get data from the inlet
    [vec,ts] = inlet.pull_sample();
    % and display it
    fprintf('%.2f\t',vec);
    fprintf('%.5f\n',ts);
end
```
***
Execute this code to see the incoming data on the command line. You can stop the executing of the code with'Control-C'
***
For receiving a marker stream in MATLAB you: 
* Instantiate the library
* Look for the stream (in this example of type Marker)
* Create the inlet
* Get data from the inlet

```
%% instantiate the library
disp('Loading the library...');
lib = lsl_loadlib();
 
% resolve a data stream...
disp('Resolving an Marker stream...');
result = {};
while isempty(result)
    result = lsl_resolve_byprop(lib,'type','Markers'); 
end

% create a new inlet
disp('Opening an inlet...');
data_inlet = lsl_inlet(result{1});

% resolve a marker stream...
disp('Resolving an marker stream...');
result = {};
while isempty(result)
    result = lsl_resolve_byprop(lib,'type','Marker'); 
end

% create a new inlet
disp('Opening an inlet...');
marker_inlet = lsl_inlet(result{1});

 
disp('Now receiving data...');
while true
    % get data from the inlet
    [vec,ts] = inlet.pull_sample();
    % and display it
    fprintf('%.2f\t',vec);
    fprintf('%.5f\n',ts);
end
```
Execute this code to see the incoming data on the command line. Every time you press or release a key on your keyboard you should see a new line in the command line displaying the name of the key, whether it is pressed or released and the time of the keypress. You can stop the executing of the code with 'Control-C'-