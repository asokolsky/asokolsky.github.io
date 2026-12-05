# Zoom PodTrak P4

I use [Zoom PodTrak P4](https://www.amazon.com/dp/B08F8HL7T7) as a hub for my
work-from-home setup.

- [Specs](https://zoomcorp.com/en/us/podtrak-recorders/podcast-recorders/podtrak-p4/#specs-panel)
- [Support](https://zoomcorp.com/en/us/podtrak-recorders/podcast-recorders/podtrak-p4/podtrak-p4-support/)
- [Operation Manual](https://zoomcorp.com/media/documents/E_P4_v2.pdf)

<img src="audio-zoom-p4.jpg" width="50%" heights="50%">

[PROS](../business-audio.html)

CONS:

- a fixed sampling rate of 44.1kHz can not be justified.
- filters are limited to Low Cut and Limiter. The latter is nice and I use it.
  Compressor is missing and is badly missed.
- no 1/4-20 mounting. As a workaround I use
  [Omoton Adjustable Tablet Stand](https://www.amazon.com/Adjustable-Upgraded-Greater-Stability-OMOTON/dp/B08LYSTZV9/).
- why two USB cables? Surely P4 can be powered from a laptop!
- sound pad and mute LEDs are too bright and are distracting, would be nice to
  control/disable brightness.
- NO indication of input overload!
- LCD display is from the 20th century. As a workaround I used OBS to set the
  levels up.
- earphone amps are REALLY noisy.

## Setup Tips

These tips come from Casey On Location's
[quick setup guide, tips and accessories video](https://www.youtube.com/watch?v=VNShNb3o9L4).
The [operation manual](https://zoomcorp.com/media/documents/E_P4_v2.pdf)
clarifies the USB power and channel-routing details.

### Reduce Noise and Improve Readability

- Turn the gain knobs of unused channels down to zero, even when no microphone
  is connected. [Video: 10:43](https://www.youtube.com/watch?v=VNShNb3o9L4&t=643s).
- Check the input selector for each microphone: use the plain mic icon for a
  dynamic mic and the lightning-marked mic icon for a condenser that needs
  +48V phantom power.
  [Video: 13:14](https://www.youtube.com/watch?v=VNShNb3o9L4&t=794s).
- Try `Menu > Settings > LCD Contrast` if the display looks washed out. Casey
  prefers 6; adjust it for your viewing angle.
  [Video: 3:42](https://www.youtube.com/watch?v=VNShNb3o9L4&t=222s).
- For an always-on desk setup, set `Menu > Settings > Auto Power Off` to `Off`.
  [Video: 5:26](https://www.youtube.com/watch?v=VNShNb3o9L4&t=326s).

### Remote Calls

- For a computer call, set channel 4's input selector to USB and enable
  `Menu > Settings > USB Mix Minus`. This keeps the computer's return audio out
  of the mix sent back to it, so the remote caller does not hear their own echo.
  The phone connection on channel 3 already has automatic mix-minus.
  [Video: 2:44](https://www.youtube.com/watch?v=VNShNb3o9L4&t=164s);
  [manual, pages 20 and 40](https://zoomcorp.com/media/documents/E_P4_v2.pdf#page=20).
- Reserve channel 3 for a phone connection and channel 4 for USB return audio
  when using those sources. Each replaces that channel's XLR input; put your
  local microphone on channel 1 or 2 when using both remote sources. Check both
  the phone's volume and channel 3's gain if a phone guest sounds too quiet.
  [Video: 11:44](https://www.youtube.com/watch?v=VNShNb3o9L4&t=704s).
- Use a 3.5mm TRRS-to-TRRS cable for the phone connection, such as the Rode SC9.
  Look for three insulating rings on each plug. For a phone without a headset
  jack, use a compatible USB-C or Lightning headset adapter that supports mic
  input as well as headphone output.
  [Video: 15:27](https://www.youtube.com/watch?v=VNShNb3o9L4&t=927s).

### Power and Recording Files

- A laptop can power the P4 through its data USB-C port with one cable: connect
  it **before switching the P4 on**. After unplugging and reconnecting that cable,
  restart the P4 to restore USB bus power.
  [Manual, page 15](https://zoomcorp.com/media/documents/E_P4_v2.pdf#page=15).
- For portable use, connect a USB power bank to the separate `DC 5V` USB-C port.
  This leaves the data port available for a computer connection.
  [Video: 21:34](https://www.youtube.com/watch?v=VNShNb3o9L4&t=1294s).
- If you use rechargeable AA batteries, select `Ni-MH` under
  `Menu > Settings > Battery` so the remaining-charge indication matches them.
  [Video: 23:46](https://www.youtube.com/watch?v=VNShNb3o9L4&t=1426s).
- Format a new SD card in the P4 using `Menu > Settings > SD Card > Format`.
  Back up existing files first: formatting erases the card.
  [Video: 5:49](https://www.youtube.com/watch?v=VNShNb3o9L4&t=349s).
- To copy recordings without removing the SD card, connect the data USB-C port
  to your computer and select `Menu > File Transfer`.
  [Video: 8:12](https://www.youtube.com/watch?v=VNShNb3o9L4&t=492s).

### Mounting

A smartphone clamp with a 1/4-20 socket plus a small ball-head tabletop tripod
is another workaround for the missing mounting thread. It lets you raise and
tilt the P4 to see the display. Choose a clamp that fits securely without
blocking controls or ports.
[Video: 39:52](https://www.youtube.com/watch?v=VNShNb3o9L4&t=2392s).
