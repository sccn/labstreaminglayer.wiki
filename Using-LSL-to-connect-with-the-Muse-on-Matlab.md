This is the series of steps to connect with the Muse.

1. Download the Muse SDK from http://developer.choosemuse.com

2. Pair your computer with your Muse headset and connect to your Muse using muse-io (replace Muse-XXXX with the name of your Muse device as it shows in the Bluetooth settings)

> `muse-io --device Muse-XXXX --lsl-eeg EEG `

> A successful connection should show like

> ![](screenshots/muse1lsl.png)

3. Now the stream should be visible on your local network. To check this is the case, the easiest is to download the  [LSL LabRecorder version 1.12d](ftp://sccn.ucsd.edu/pub/software/LSL/Apps/LabRecorder-1.12d.zip) for data acquisition. This will show you which streams are available and save them in XDF format if you wish to.

4. Clone and compile the [liblsl repository](https://github.com/sccn/liblsl) including the Matlab-specific librairies. Alternatively, use this [binary for Matlab](ftp://sccn.ucsd.edu/pub/software/LSL/SDK/liblsl-Matlab-1.11.zip)

5. Start Matlab and add the folder liblsl-Matlab **with subfolder** to the Matlab path.

6. Clone the [Matlab viewer](https://github.com/labstreaminglayer/App-MATLABViewer/) or [download a zip version of the code](ftp://sccn.ucsd.edu/pub/software/LSL/Apps/MATLAB%20Viewer-1.10.zip)

6. Go to the folder above and execute _vis_stream_ from the Matlab command prompt

**Alternative solution**

1. and 2. are identical

3. Clone [BCILAB](https://github.com/sccn/BCILAB). BCILAB contains a version of the Matlab viewers as well as liblsl binaries for Matlab.

4. Start matlab and go to the folder above and type

> `bcilab`

4. Go to the subfolder code/visualization of BCILAB and run _vis_stream_ (select all defaults and press OK)

5. If you have problem (such as Error using supergui (line 122) supergui error: argument 'fig' must be numeric), it could be due to the fact that you are using a newer Matlab version that is not compatible with some functions of BCILAB. If this is the case, then install the latest version of [EEGLAB](https://github.com/sccn/eeglab) which will overload the functions that cause problem. Go to the newly downloaded EEGLAB folder and type _eeglab_. Try again to run _vis_stream_ as in 3.

You should now be able to stream Muse data

![](screenshots/muse2lsl.png)
