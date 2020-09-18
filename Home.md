Welcome to the MAD-ATV wiki!
![MAD-Banner](https://raw.githubusercontent.com/Map-A-Droid/MAD/c8f610afb48c178f48248f38aa1d7d18608c5d55/static/banner_small_web.png)

# Which box should I buy?
* Make sure whatever you buy has 2gb of ram!

* The a95xf1 has had wide testing with no problems!
* tx9s costs as much as a95xf1 but outperforms it with its faster cpu. Many people recommend this box now.
* We have had a lot of good experience with the X96 mini until while back. The new model boards are unflashable. If you get yours from cec you are definitely safe. See [FAQ #6](https://github.com/Map-A-Droid/MAD-ATV/blob/master/FAQ.md#question-6-not-flashable-x96-mini-version) for more info.
* The R95S s905x works well in 32bit but there is no 64bit
* do not buy T95s1 boxes
See the [Device-list](https://github.com/Map-A-Droid/MAD-device-list) for more boxes.

# Download ROM
We have worked on some mostly pre-configured ROMs for scanning with MAD. Here they are!
<br>The first step is to download the right ROM for your box.
<br>There are 32bit and 64bit ROMs. The 64bit rom is newer and is running well, but has no wifi. Eventually Niantic will stop supporting 32bit.
<br>Click [releases](https://github.com/Map-A-Droid/MAD-ATV/releases) to find them.
<br> use s905w download for x96mini, a95xf1, or other s905w CPU
<br> usr s912 download for tx9s and maybe some other non lpddr boxes
<br> use s905x download for R95S or other s905x CPU


# Flashing instructions
<br>I Recommend the USB burn tool but you have 2 options for windows and one for Linux/osX:
* Windows: USB burn tool [README](https://github.com/Map-A-Droid/MAD-ATV/blob/master/README_usbflashing.md) and [download](https://github.com/Map-A-Droid/MAD-ATV/releases/download/tools/USB_Burning_Tool_setup_v2.1.7.0.exe)
* Windows: Burn card maker [README](https://github.com/Map-A-Droid/MAD-ATV/blob/master/README_sdflashing.md) and [download](https://github.com/Map-A-Droid/MAD-ATV/releases/download/tools/Burn_Card_Maker_V2.0.3.zip)
* Linux/osX: Make your own boot card manually with directions from [here](https://www.cnx-software.com/2016/11/19/how-to-create-a-bootable-recovery-sd-card-for-amlogic-tv-boxes/)

# README
* For instructions on setting up a box running 64bit rom use this [64bit README](https://github.com/Map-A-Droid/MAD-ATV/blob/master/README_64bit.md) <br>
* For instructions on setting up a box running 32bit rom use this [32bit README](https://github.com/Map-A-Droid/MAD-ATV/blob/master/README_installation.md) <br>
* If you have issues, please see the [FAQ](https://github.com/Map-A-Droid/MAD-ATV/blob/master/FAQ.md)
* To learn about files you can use to customize the MAD rom, see [this page](https://github.com/Map-A-Droid/MAD-ATV/blob/master/README_madfiles.md)
* To learn about pimped ATV setups (relays, fans, power management, etc) see [beavis' pimpmyatv repo](https://github.com/madBeavis/PimpMyAtv/)

# Helping improve README files
All of the READMEs were added to the git instead of the wiki so that you can submit PR's to make things better. If somebody has fixes or updates for the READMEs or wants to add pictures to them, please submit PRs. Also please help fill in the FAQ!