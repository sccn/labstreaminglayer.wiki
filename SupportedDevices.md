# Overview

The lab streaming layer was originally developed to facilitate human-subject experiments that involve multi-modal data acquisition, including both brain dynamics (primarily EEG), physiology (EOG, EMG, heart rate, respiration, skin conductance, etc.), as well as behavioral data (motion capture, eye tracking, touch interaction, facial expressions, etc.) and finally environmental and program state (for example, event markers).

# Supported EEG Hardware
The majority of EEG systems on the market are currently compatible with LSL. The following devices support LSL via vendor-provided software:
  * [ANT eego sports](https://www.ant-neuro.com/products/eego_sports)
  * [Cognionics (all headsets)](http://www.cognionics.com/)
  * [EB Neuro BE Plus LTM](http://www.ebneuro.biz/en/neurology/ebneuro/galileo-suite/be-plus-ltm)
  * [InteraXon Muse](http://www.choosemuse.com/)
  * [mBrainTrain SMARTING](http://www.mbraintrain.com/smarting/)
  * [neuroelectrics Enobio](http://www.neuroelectrics.com/products/enobio/)
  * [OpenBCI (all headsets)](http://docs.openbci.com/software/06-labstreaminglayer)

The following systems are supported by programs included in the LSL distribution (untested systems marked with a (u)):
  * [ABM B-Alert X4/X10/X24 wireless](BAlert.wiki) (u)
  * [BioSemi Active II Mk1 and Mk2](Biosemi.wiki)
  * [Blackrock Cerebus/NSP](https://github.com/labstreaminglayer/App-BlackrockTimestamps) (timestamps only)
  * [Brain Products ActiChamp series](ActiChamp.wiki)
  * [Brain Products BrainAmp series](BrainAmpSeries.wiki)
  * [BrainVision RDA client](BrainVisionRDA.wiki)
  * [Cognionics dry/wireless](Cogionics.wiki)
  * [EGI AmpServer](EGIAmpServer.wiki)
  * [Enobio dry/wireless](Enobio.wiki) (u)
  * [g.Tec g.USBamp](https://github.com/labstreaminglayer/App-g.Tec/tree/master/g.USBamp) (buggy at high sampling rates)
  * [g.Tec g.NEEDaccess](https://github.com/labstreaminglayer/App-g.Tec/tree/master/g.NEEDaccess) (including g.USBamp, g.HIamp, g.Nautilus)
  * [MINDO dry/wireless](MINDO.wiki)
  * [Neuroscan Synamp II and Synamp Wireless](Neuroscan.wiki) (u)

 
The following systems are also supported by a separate program, the [OpenViBE acquisition server](OVAS.wiki) (unstable systems marked with a (u)):
  * ANT Neuro ASALAB EEG
  * Brain Products QuickAmp, V-Amp, and BrainAmp series
  * CTF/VSM (u)
  * EGI NetAmp (u)
  * g.USBamp
  * Emotiv EPOC
  * Micromed SD LTM
  * MindMedia NeXus32
  * Mitsar EEG 202 (u)
  * OpenEEG ModularEEG and MonolithEEG
  * TMSi Porti32 and Refa32

# Supported Eye Tracking Hardware
Several eye tracking systems are currently supported by LSL and included in the distribution (untested systems marked with a (u)):
  * Eye Tribe Tracker Pro
  * [SMI iViewX](IViewX.wiki)
  * [SMI Eye Tracking Glasses](IViewNG.wiki)
  * SR Research Eyelink (very basic)
  * [Tobii Eye trackers](Tobii.wiki) (u)
  * Custom 2-camera eye trackers (with some hacking)
  * [Pupil-Labs](https://github.com/labstreaminglayer/App-PupilLabs)

# Supported Human Interface Hardware
A wide range of Windows-compatible input hardware is supported by LSL and included with the distribution:
  * [Computer mice, trackballs, presenters, etc.](Mouse.wiki)
  * [Computer keyboards](Keyboard.wiki)
  * [DirectX-compatible joysticks, wheels, gamepads and other controllers](GameController.wiki)
  * [Nintendo Wiimote and official expansions](Wiimote.wiki)

# Supported Motion Capture Hardware
Several motion-capture systems are currently supported by LSL and included in the distribution. These are:
  * [AMTI force plates with serial I/O](AMTIForcePlate.wiki)
  * [PhaseSpace](PhaseSpace.wiki)
  * [Microsoft Kinect](KinectMocap.wiki)
  * [NaturalPoint OptiTrack](OptiTrack.wiki) (some versions)
  * [OpenVR](https://github.com/labstreaminglayer/App-OpenVR)
  * [Qualisys](https://github.com/qualisys/qualisys_lsl_app)

# Supported Multimedia Hardware
Support for standard Windows-compatible multimedia hardware is included:
  * DirectShow-compatible video hardware
  * [PC-compatible sound cards](AudioCaptureWin.wiki)

# Supported Stimulation Hardware
The following stimulation devices (TMS, TDCS / TACS) have LSL support:
  * [Soterix Medical MXN-33 Transcranial Electrical Stimulator](https://soterixmedical.com/research/hd/mxn-33)

# Supported Stimulus Presentation Software
The following stimulus presentations systems are usable out of the box with LSL:
  * [Neurobehavioral Systems Presentation](https://www.neurobs.com/)
  * [iMotions](https://www.imotions.com/)
  * Psychopy (using LSL for Python)
  * PsychToolbox (using LSL for MATLAB)
  * Unity (using LSL for C#)

# Miscellaneous Hardware
The following miscellaneous hardware is supported:
  * [Generic serial port](SerialPort.wiki)