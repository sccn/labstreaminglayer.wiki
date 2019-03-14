This is the serries of steps to connect with the Muse.

1. Download the Muse SDK from http://developer.choosemuse.com

2. Pair your computer with your Muse headset

2. Connect to your Muse using muse-io (replace Muse-XXXX with the name of your Muse device as it shows in the Bluetooth settings)

muse-io --device Muse-XXXX --lsl-eeg EEG 

A succesfful connection should show like

`Device to connect to: Muse-XXXX`
`Connecting to paired device "Muse-8ACC":       2019-03-14 12:50:34.772 muse-io[47798:1470684] instantiateOnDevice for regular`
`Connecting to paired device "Muse-8ACC": open!`
`Connected.                                     `

`================== Muse Status ==================`
  `Muse Hardware:         18.0.0`
  `Muse Firmware:         7.8.0`
  `Muse Firmware type:    Consumer`
  `Muse Bootloader:       7.2.5`
  `Build No:              56`
  `BT Mac Address:        0006666F8ACC`
  `BT Firmware:           Ver 5.45 IAP 10`
  `Serial:                1180-N2CR-8ACC`
  `Preset:                14`
  `Filters Enabled:       true`
    `- Notch Frequency:   60Hz`
  `Accelerometer Enabled: true`
  `EEG Sample Frequency:  3520Hz`
  `EEG Output Frequency:  220Hz`
  `EEG Samples Bitwidth:  10`
  `EEG Channel Count:     4`
  `EEG Channel Layout:    TP9 FP1 FP2 TP10 `
  `Downsampling:          16`
  `Output Mode:           SEROUT_COMPRESS`
`=================================================`

`bits/second: 7817	receiving at: 220.18Hz 		dropped samples: 0`
`Battery:  [==                  ]+  10%  voltage: 3.58mV`

3. Now the stream should be visible on all your local network. To check this is the case, the easiest is to 