The LabRecorder supports you in structuring your recording session using a config file. In the config file you can define streams that need to be present before the data acquisition can start. This is useful to assure that all streams you want to record are active at the beginning of the recording. If one of the streams is missing, the LabRecorder will warn you about this. 

By default, the dile defaul_config.cfg is loaded upon start. Under File>Load configuration... you can select a different config file. You can also directly open LabRecorder with a specific configuration file. 
You this you can generate a shortcut for the lab recorder an add `-c name_of_your_config_file.cfg`. 

In the config file you can specify: 
## Storage location
 The default file name can be something like C:\\Recordings\\untitled.xdf, but can also contain a 
 placeholder for a running number (incremented per experiment session) called %n, and a 
 placeholder for a "block" label %b (if the config script provides a list of block names that 
 consitute a session.

 The syntax is as in: 

`StorageLocation = "C:\\Recordings\\subject%n\\block_%b.xdf"`

## Required streams
This is optionally a list of streams that are required for the recording; 
 a warning is issued if one of the streams is not present when the record button is pressed

 The syntax is as in: 

`RequiredStreams = ["BioSemi (MyHostname)","PhaseSpace (MyHostname)","Eyelink (AnotherHostname)"]`

 where the format is identical to what the LabRecorder displays in the "Record from streams" list.

## Block Name 


