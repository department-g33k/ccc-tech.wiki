## When there is no Livestream Audio

Audio from the front-of-house mixer is fed to the video streaming switcher by way of a "Dante" network, which sends audio over network connections.

* SQ7 - downstairs board (FOH or front-of-house)
* LS9 - upstairs board (Streaming Mixer)


#### If there is no audio at the streaming switcher, try these steps:
- Unplug & reconnect the network connections
  - at the back of the LS9
  - at the network switch in the downstairs sound booth
  - at the back of the SQ7
- In the past, if the Music computer isn't on, audio may not work
- While rebooting the FOH mixer rarely has any effect, rebooting the upstairs board may help.

On Sunday, November 10th, Matt determined that the Upstairs Board was configured as the master clock source.  This had the effect that if the FOH board was turned on before the upstairs board (which happens 99% of the time) it's Dante subsystem wouldn't find a clock source.  Only after the upstairs board was turned on, and the downstairs board disconnected then reconnected to the Dante network would it find a clock source and send audio.

The master clock for the entire dante network was set to use internal clock on the LS9 upstairs. I believe this was the root cause of the recurring issue of having to reset the dante ethernet interface on the SQ7 if the LS9 is powered up after the SQ7.  When we changed to using the SQ7 as the master clock, we lost all audio on the LS9. Looking through some documentation, we found that you need to change the clock source on the LS9 to one of the dante cards. When we did that, we then had audio at the LS9. Time will tell, but we should now be able to power up the mixers in any sequence and dante should work. 

I also believe we have a cabling issue with one of the cat5's between the booth and upstairs as it's showing 100mbit speed instead of the expected 1000mbit speed. We can add that cable replacement to the to-do list
