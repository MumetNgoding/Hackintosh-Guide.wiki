# Hackintosh-ASUS-X451CA-Notebook
<img src="https://www.asus.com/media/global/products/KpjZW125TsOGRbzp/holdx2gTB2fmC2E0_500.jpg" alt="asus" align="center">

## Specs :
- [x] <b>Model Laptop</b>: Asus X451CA
- [x] <b>Processor</b>: Intel® Core™ i3 3217U (IvyBridge)
- [x] <b>Graphics</b>: Intel HD Graphics 4000 (IvyBridge) HDMI
- [x] <b>RAM</b>: 4 GB 1600 MHz DDR3
- [x] <b>HDD</b>: 320GB SATA HDD (GUID Partition Table)
- [x] <b>Audio</b>: Realtek ALC270
- [x] <b>Wifi</b>: Qualcomm Atheros AR9485 Wireless Network Adapter
- [x] <b>Ethernet</b>: Realtek RTL81xE 
- [x] <b>Camera</b>: HD Web Camera 
- [x] <b>Interface</b>: 1 x COMBO audio jack, 1 x USB 3.0 port(s), 1 x USB 2.0 port(s), 1 x RJ45 LAN Jack for LAN insert, 1 x HDMI, 1 x SD card reader, 1X AC adapter plug ..

### What's Working?

- [x] Audio Realtek ALC270 with layout-id 21 + Internal Microphone (Lilu.kext + AppleALC.kext)
- [x] QE/CI Intel HD Graphics 4000 (Native)
- [x] Display Brightness PNLF with Fn Key (SSDT_PNLF.aml + DSDT Patch)
- [x] Atheros AR9485 Wifi (IO80211Family.kext)
- [x] LAN Ethernet Realtek RTL81xE (RealtekRTL8111.kext)
- [x] Battery Indicator (DSDT Patch for ASUS + ACPIBatteryManager.kext)
- [x] WebCam for Facetime HD Camera Built-In
- [x] USB3.0 Port Must be Rename XHCI to XHC in config.plist, USB2.0 Ports Rename EHC1/EHC2 to EH01/EH02 (DSDT Patch for USB Power)
- [x] Sleep and Wake (DSDT Patch _PRW 0x0D USB3 (INSTANT WAKE) / FOR SLEEP)
- [x] Power Management CPU (Generate with SSDT Generator) for sync to CPUFriend.kext and CPUFriendDataProvider.kext
- [x] Dual Monitor (Use DVI to HDMI Converter)
- [x] Restart and Shutdown
- [x] Etc..

### Not yet Tested?

- [x] Touchpad (Flexible Problem)
- [x] CardReader
- [x] Etc..

### Config.plist : 
- [x] config_HD4000_1366x768.plist

## Reference OS-X-Config.plist Laptop Config By Rehabman : 
[Config.plist](https://github.com/RehabMan/OS-X-Clover-Laptop-Config/blob/master/config_HD4000_1366x768.plist)

### Generally DSDT Patch List : 
- [x] Fix _WAK Arg0 v2
- [x] HPET Fix
- [x] SMBUS Fix
- [x] IRQ Fix
- [x] RTC Fix
- [x] OS Check Fix
- [x] Fix Mutex with non-zero SyncLevel
- [x] Fix PNOT/PPNT 
- [x] Add IMEI
- [x] 7-series/8-series USB
### Add On DSDT Patch List : 
- [x] APPLE Names
- [x] Rename GFX0 IGPU
- [x] _PRW 0x0D USB3 (INSTANT WAKE)
- [x] graphics_Rename-B0D3
- [x] Fn Key F5 + F6 For Brightness
## References DSDT Patch : 
[Tonymacx86 By Rehabman](https://www.tonymacx86.com/threads/guide-patching-laptop-dsdt-ssdts.152573/)  ||
[Fn Key Brightness By Badruzeus](https://www.facebook.com/groups/hackintosh.indonesia/permalink/10154292291973649/)

### SSDT Patch List : 
- [x] SSDT-PNLF.aml (For Brightness Slider)
- [x] SSDT-Fan.aml (Fan Sensor RPM)
- [x] SSDT.aml (Cpu Power Management)

### KEXT/Other List : 
- [x] AppleAlc (Audio)
- [x] ACPIBatteryManager (Battery Indicator)
- [x] FakeSmc (With Plugins Sensors)
- [x] USBInjectAll.kext (Removed at Changelog V.1.0)
- [x] Lilu.kext
- [x] WhateverGreen.kext
- [x] VoodooPS2Controller.kext

### KEXT/Other Add On List : 
- [x] CPUFriend.kext
- [x] CPUFriendDataProvider.kext

### KEXT in System/Library/Extension List : 
- [x] IO80211Family.kext (Wifi)
- [x] RealtekRTL8111.kext (Ethernet)

## Reference : 
[CpuFriend By Piker-Alpha](https://github.com/Piker-Alpha/ssdtPRGen.sh) || [Kext By Rehabman](https://bitbucket.org/%7Be26fb9ce-5cc2-4e36-8576-7a8faae8e194%7D/)

### Screenshot : 
- About-Mac

<img src="https://github.com/MumetNgoding/Hackintosh-Guide/blob/master/Screenshoot/AboutMac.png" alt="macOS Mojave" align="center">


- Desktop

<img src="https://github.com/MumetNgoding/Hackintosh-Guide/blob/master/Screenshoot/Desktop.png" alt="macOS Mojave" align="center">


- DSDT-List

<img src="https://github.com/MumetNgoding/Hackintosh-Guide/blob/master/Screenshoot/DSDT-List.png" alt="macOS Mojave" align="center">

- DualMonitor

<img src="https://github.com/MumetNgoding/Hackintosh-Guide/blob/master/Screenshoot/DualMonitor.png" alt="macOS Mojave" align="center">

- FolderStructur

<img src="https://github.com/MumetNgoding/Hackintosh-Guide/blob/master/Screenshoot/FolderStructur.png" alt="macOS Mojave" align="center">

- HackintoolUSB

<img src="https://github.com/MumetNgoding/Hackintosh-Guide/blob/master/Screenshoot/HackintoolUSB.png" alt="macOS Mojave" align="center">

- [x] Changelog V.1.0 HackintoolUSB

<img src="https://github.com/MumetNgoding/Hackintosh-Guide/blob/master/Screenshoot/ChangelogHackintoolUSB.png" alt="macOS Mojave" align="center">

- IntelSensor

<img src="https://github.com/MumetNgoding/Hackintosh-Guide/blob/master/Screenshoot/IntelSensor.png" alt="macOS Mojave" align="center">

- [x] Changelog V.1.0 Intel-Sensor

<img src="https://github.com/MumetNgoding/Hackintosh-Guide/blob/master/Screenshoot/ChangelogIntelSensor.png" alt="macOS Mojave" align="center">

- KextList

<img src="https://github.com/MumetNgoding/Hackintosh-Guide/blob/master/Screenshoot/KextList.png" alt="macOS Mojave" align="center">

- [x] Changelog V.1.0 Kext-List

<img src="https://github.com/MumetNgoding/Hackintosh-Guide/blob/master/Screenshoot/ChangelogKextList.png" alt="macOS Mojave" align="center">

- PCI-List

<img src="https://github.com/MumetNgoding/Hackintosh-Guide/blob/master/Screenshoot/PCI-List.png" alt="macOS Mojave" align="center">

- SMCSensor

<img src="https://github.com/MumetNgoding/Hackintosh-Guide/blob/master/Screenshoot/SMCSensor.png" alt="macOS Mojave" align="center">

- Sensor

<img src="https://github.com/MumetNgoding/Hackintosh-Guide/blob/master/Screenshoot/Sensor.png" alt="macOS Mojave" align="center">

- SpeedTest

<img src="https://github.com/MumetNgoding/Hackintosh-Guide/blob/master/Screenshoot/SpeedTest.png" alt="macOS Mojave" align="center">

- USB-List

<img src="https://github.com/MumetNgoding/Hackintosh-Guide/blob/master/Screenshoot/USB-List.png" alt="macOS Mojave" align="center">

- [x] Changelog V.1.0 USB-List

<img src="https://github.com/MumetNgoding/Hackintosh-Guide/blob/master/Screenshoot/ChangelogUSBList.png" alt="macOS Mojave" align="center">

- IOReg-XCPM

<img src="https://github.com/MumetNgoding/Hackintosh-Guide/blob/master/Screenshoot/XCPM.png" alt="macOS Mojave" align="center">

## ChangeLog V.1.0 :

- [x] Update Configuration Config.plist
- [x] Update Configuration CPU PowerManagement
- [x] Update Clover Version 5070
- [x] Update Configuration DSDT for Native All USB Port
- [x] Added Folder Inject CPU
- [x] Added Boot Args (using -xcpm)
- [x] Native All USB Port without Kext or Injector (Remove USBInjectAll.kext)


### Special Thanks and Credits to :

[Apple](https://www.apple.com) | [Clover](https://sourceforge.net/projects/cloverefiboot) | [Acidanthera](https://github.com/acidanthera) | [Rehabman](https://github.com/RehabMan/Laptop-DSDT-Patch) | [Mieze](https://github.com/Mieze/RTL8111_driver_for_OS_X) | [Mirone](https://github.com/Mirone/AppleHDAPatcher) | [EmlyDinesh](https://osxlatitude.com/forums/topic/1948-elan-focaltech-and-synaptics-smart-touchpad-driver-mac-os-x) | [AnV](https://github.com/andyvand/FixEDID_Devel) | [Piker R. Alpha](https://github.com/Piker-Alpha/ssdtPRGen.sh) | [InsanelyMac](https://www.insanelymac.com/forum) | [Olarila](http://olarila.com/forum) | [OSXLatitude - Forum](https://osxlatitude.com/forums) | [Forum Hackintosh Indonesia - Facebook](https://www.facebook.com/groups/259810757548439/) | [Olarila Hackintosh - Facebook](https://www.facebook.com/groups/olarila/) | <b>And Other Developers</b> who aren't mentioned.

### You can give me a cup of coffee :) : 
- Bitcoin : 3Hz6QVak8tYo7x84i8t3WA3BZoSmtv2Yzu
- Ethereum or Erc20 Token : 0xaabeF4Fb5902950503c2d9a87396D7389DA734c5
- Doge : DTk6Pyo1mLBxkhnhLAfNpyWsarV3EkwLco
- Ovo By Message on Facebook
- Dana By Message on Facebook

### You can Find me in Facebook : 
- [Nugroho](www.facebook.com/pwnable)

### Thankyou Verymuch :*
- Please Correct me if wrong and add Label in Issue