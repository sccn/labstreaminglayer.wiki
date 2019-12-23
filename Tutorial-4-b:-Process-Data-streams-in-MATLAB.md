This is the second part of Tutorial 4. You should do [Tutorial 4 a: Receive data streams in MATLAB](https://github.com/sccn/labstreaminglayer/wiki/Tutorial-4:-Receive-Data-streams-in-MATLAB) before you start with this. 

In this tutorial, you will learn how to directly process an incoming data stream after some marker event. 

For this tutorial you need  
* A Windows Computer with a microphone (For this tutorial you should reduce the sampling frequency of your audio interface. )
* MATLAB 
* The [LSL AudioCapture App](https://github.com/labstreaminglayer/App-AudioCapture/releases) (for streaming the microphone input)
* The [LSL Keyboard App](ftp://sccn.ucsd.edu/pub/software/LSL/Apps/) (for streaming key presses and releases)
* The [LSL Mouse App](ftp://sccn.ucsd.edu/pub/software/LSL/Apps/) (for streaming mouse button presses and releases and mouse positions)
You could use the LabRecorder for saving all data streams for an offline analysis of the data. 

The LSL App can be downloaded from the ftp as .zip files. 
***
```
% instantiate the library
disp('Loading the library...');
lib = lsl_loadlib();

% resolve a data stream...
disp('Resolving a Data stream...');
result = {};
while isempty(result)
    result = lsl_resolve_byprop(lib,'name','AudioCaptureWin'); end

% create a new data inlet
disp('Opening a data inlet...');
data_inlet = lsl_inlet(result{1});


% resolve a marker stream...
disp('Resolving a marker stream...');
result = {};
while isempty(result)
    result = lsl_resolve_byprop(lib,'name','MouseButtons'); end

% create a new marker inlet
disp('Opening a marker inlet...');
marker_inlet = lsl_inlet(result{1});

disp('Now receiving data...');
while true
    % get data from the inlet
    [pos,ts] = inlet.pull_sample();
    % and display it
    fprintf('%.2f\t',pos);
    fprintf('%.5f\n',ts);
end
```