**Data repository:** https://drive.google.com/drive/u/1/folders/1CZAWOJIRUezTlZwUd391dDPrKGHZL-z1

Instructions for getting DeathStarBench running on a cluster of Pixel 3As.

1. **Background on what we're doing**

    For the Pixels (sargo) we use Halium version 9.0. https://docs.ubports.com/en/latest/porting/introduction/Intro.html

2. **Prepare the phone:**

    Revert the factory image according to the instructions here: https://devices.ubuntu-touch.io/device/sargo/. Unlock the bootloader.

3. **Prepare your build environment:**
    https://docs.ubports.com/en/latest/porting/build_and_boot/H9_setup_sources.html
    Note: `repo sync` will take a _long_ time
