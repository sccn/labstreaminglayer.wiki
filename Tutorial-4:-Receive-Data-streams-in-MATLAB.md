LSL also provides the possibility to easily read in data streams. [Here](https://github.com/sccn/labstreaminglayer/wiki/ExampleCode.wiki) you can find example code on how to receive (and send) data for different programming languages (C, C++, Python, Java, C#, Matlab).

In this tutorial, you will learn how to receive a data stream and a marker stream in MATLAB,  and how to control data recording based on an event in the marker stream. 

 

In MATLAB you 
* instantiate the library
* look for the stream (in this example of type EEG)
* create the inlet
* get data from the inlet
```
%% instantiate the library
disp('Loading the library...');
lib = lsl_loadlib();

% resolve a stream...
disp('Resolving an EEG stream...');
result = {};
while isempty(result)
    result = lsl_resolve_byprop(lib,'type','EEG'); end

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