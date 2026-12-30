Synkaeon - device tree changelog
================================

2026.12.31
----------
- calls: fixed a crash loop of the IMS service, which handles VoLTE and Wi-Fi Calling - when the carrier rejected the registration of one SIM card, the service crashed every 17 seconds for both cards.


2026.12.30
----------
- moved from Evolution X to Synkaeon and adapted the device tree to Android 17 QPR2 - the changes below are compared to the last Evolution X build, [2026.12.29](https://github.com/QuinceROMs/evolutionx_changelog)
- kernel: renamed from Neptune to Triton - still based on Linux 7.3.11
- always on display: the clock no longer disappears when the phone goes to sleep - it came back only for a moment each time the phone woke up, which looked like flickering
- always on display: the phone reaches its deepest sleep state with it turned on - the proximity sensor kept the audio DSP awake all the time, so it is not used there anymore, as in OxygenOS on the OnePlus 7, and the display no longer turns off by itself in a pocket or face down
- display: the background behind dialogs is dimmed again
- display: elements fading over wide color photos and videos, such as the touch pointer, no longer get a white background
- charging: the charging animation no longer plays again and again when the battery is full
- kernel: added fixes by juanmacasado, adapted to our tree
  - display: color profiles work again on the OnePlus 7 - all of them looked the same
  - charging: the phone no longer draws up to 3 A from a computer through a USB-A cable - this could make the USB connection drop
  - charging: a computer is recognized also when the plug goes in slowly - it was taken for an unknown charger until the cable was plugged in again
  - fingerprint: the reader area lights up also when unlocking was started on the always on display
  - video recording: the video encoder is woken up before it is stopped - it did not respond while asleep
- kernel (KernelSU builds): modules can add SELinux rules for netlink messages
- Wi-Fi Display: replaced Qualcomm's proprietary libraries with the open implementation from the ROM, because they do not match Android 17 QPR2 - not tested with a TV yet
- removed Sound Amplifier - it can be installed from the Play Store.
