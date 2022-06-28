## Kernel Set Up
**Data repository:** https://drive.google.com/drive/u/1/folders/1CZAWOJIRUezTlZwUd391dDPrKGHZL-z1

Instructions for getting DeathStarBench running on a cluster of Pixel 3As.

1. **Background on what we're doing**

    For the Pixels (sargo) we use Halium version 9.0. https://docs.ubports.com/en/latest/porting/introduction/Intro.html

2. **Prepare the phone:**

    Revert the factory image according to the instructions here: https://devices.ubuntu-touch.io/device/sargo/. Unlock the bootloader.

3. **Put UT on the phone**

    Now follow the instructions to put Ubuntu Touch on the phone.

3. **Prepare your build environment:**
    https://docs.ubports.com/en/latest/porting/build_and_boot/H9_setup_sources.html
    Note: `repo sync` will take a _long_ time

4. **Reconfigure**
From the data repository (linked above), download `halium_instruction.sh`, and move to your halium build directory.<br>

Run the script, and you should eventually see the kernel config menu:<br>
![Screenshot from 2022-06-27 15-11-45](https://user-images.githubusercontent.com/31748304/176045560-04733a27-3aa4-434a-accf-8db6d82dfa70.png)

You will then have to manually enable the following options: <br>
* **mqueue**: General setup --> POSIX message queues
* **vxlan**: Device drivers --> Network device support --> Network core driver support --> Virtual eXtensible Local Area Network (VXLAN)
* **overlayfs**: File system --> Overlay filesystem support

To select, press enter 1-2 times until the option is selected with a `*`

### Troubleshooting

1. On Ubuntu, you may have to install libtinfo `sudo apt-get install libtinfo5`

2. If you have to run the script more than once, in between you should cd into `kernel/google/bonito` and run `git checkout scripts`

## Docker and other dependencies