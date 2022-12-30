![6-channel-speaker-selector](images/6ch-spk-selector-doc-main.jpg)

This project is a DIY six-channel stereo speaker selector based on [STC15W201](https://s.click.aliexpress.com/e/_DFtPren) MCU. The purpose of this electronic switch is to share a pair of speakers between six stereo audio systems.

To select each speaker channel, we use a couple of 12V DPDT relays. These relays interface to 74HC595 through a ULN2001D, 3-channel Darlington transistor array IC.