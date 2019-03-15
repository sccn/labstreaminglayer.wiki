This is the serries of steps to connect with the Muse.

1. Download the Muse SDK from http://developer.choosemuse.com

2. Pair your computer with your Muse headset and connect to your Muse using muse-io (replace Muse-XXXX with the name of your Muse device as it shows in the Bluetooth settings)

`muse-io --device Muse-XXXX --lsl-eeg EEG `

A successful connection should show like

_Device to connect to: Muse-XXXX_

_Connecting to paired device "Muse-8ACC":       2019-03-14 12:50:34.772 muse-io[47798:1470684] instantiateOnDevice for regular_
_Connecting to paired device "Muse-8ACC": open!_
_Connected.                                     _

_================== Muse Status ==================_
  _Muse Hardware:         18.0.0_
  _Muse Firmware:         7.8.0_
  _Muse Firmware type:    Consumer_
  _Muse Bootloader:       7.2.5_
  _Build No:              56_
  _BT Mac Address:        0006666F8ACC_
  _BT Firmware:           Ver 5.45 IAP 10_
  _Serial:                1180-N2CR-8ACC_
  _Preset:                14_
  _Filters Enabled:       true_
    _- Notch Frequency:   60Hz_
  _Accelerometer Enabled: true_
  _EEG Sample Frequency:  3520Hz_
  _EEG Output Frequency:  220Hz_
  _EEG Samples Bitwidth:  10_
  _EEG Channel Count:     4_
  _EEG Channel Layout:    TP9 FP1 FP2 TP10 _
  _Downsampling:          16_
  _Output Mode:           SEROUT_COMPRESS_
_=================================================_

_bits/second: 7817	receiving at: 220.18Hz 		dropped samples: 0_
_Battery:  [==                  ]+  10%  voltage: 3.58mV_

3. Now the stream should be visible on all your local network. To check this is the case, the easiest is to download the  [LSL LabRecorder version 1.12d](ftp://sccn.ucsd.edu/pub/software/LSL/Apps/LabRecorder-1.12d.zip) for data acquisition. This will show you which streams are available and save them in XDF format if you wish to.

4. Clone and compile the [liblsl repository](https://github.com/sccn/liblsl) including the Matlab-specific program. Alternatively, use this [binary for Matlab](ftp://sccn.ucsd.edu/pub/software/LSL/SDK/liblsl-Matlab-1.11.zip)

5. Start Matlab and add this folder **with subfolder** to the Matlab path.

6. Clone the [Matlab viewer](https://github.com/labstreaminglayer/App-MATLABViewer/) or [download the code](ftp://sccn.ucsd.edu/pub/software/LSL/Apps/MATLAB%20Viewer-1.10.zip)

6. Go to this folder and execute _vis_stream_ from the Matlab command prompt

Alternative solution

1. and 2. are identical

3. Clone [BCILAB](https://github.com/sccn/BCILAB)

2. Second start matlab and go to the folder above and type

`bcilab`

3. Go to the subfolder code/visualization of BCILAB and run _vis_stream_ (select all defaults and press OK)

4. If you have problem (such as Error using supergui (line 122) supergui error: argument 'fig' must be numeric), it could be due to a newer Matlab version that BCILAB does not understand. If this is the case, then install the latest version of [EEGLAB](https://github.com/sccn/eeglab) go to the newly downloaded folder and type _eeglab_. Try again to run _vis_stream_ as in 3.


