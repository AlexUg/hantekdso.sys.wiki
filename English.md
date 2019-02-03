# Description
This is the driver for [Wine](https://www.winehq.org/). With this driver You can using original [Hantek](http://hantek.com/en/index.html) Software for oscilloscopes with your favorite Linux distr.

Build process creates two binaries: 'hantekdso.sys.fake' and 'hantekdso.sys.so'. First is the fake DLL, which must be present in '_drivers_dir_' in corresponding WINEPREFIX directory (without '.fake' extension). Second is the shared library for Linux, which must be present in '_libraries_dir_' in Wine installation directory.

Hantek Software is 32-bit software, so '_drivers_dir_' must be directory containing 32-bit drivers for Windows. Usually this is `WINEPREFIX/drive_c/windows/syswow64/drivers/`. And so '_libraries_dir_' must be containing 32-bit shared libraries in Win installation folder. For example in KDE Neon distr (based on Ubuntu) when using APT repos provided by Wine developers the stable Wine will have been installed to '/opt/wine-stable/'. In this case the '_libraries_dir_' is `/opt/wine-stable/lib/wine/`.

# Usage
After placing binaries to corresponding directories there must be done some configuration:
## Enabling dirver in Wine
In Windows registry in key 'HKEY_LOCAL_MACHINE\System\CurrentControlSet\Services\' must be present registry key which describes the driver. For example (in REAGEDI4 format):
```
[HKEY_LOCAL_MACHINE\System\CurrentControlSet\Services\HantekDSO]
"Description"="Hantek DSO Oscilloscope Driver"
"DisplayName"="Hantek DSO Oscilloscope Driver"
"ErrorControl"=dword:00000001
"ImagePath"="C:\\windows\\syswow64\\drivers\\hantekdso.sys"
"ObjectName"="LocalSystem"
"PreshutdownTimeout"=dword:0002bf20
"Start"=dword:00000002
"Type"=dword:00000001
```
"ImagePath" is the path to fake driver DLL converted to 'Windows style'. 'Windows style'-ed drive "C:" corresponds 'WINEPREFIX/drive_c' in 'Linux-style'.
## Filling known devices database
Driver uses 'known devices database'. This DB holds settings for known Hantek Oscilloscopes. DB placed in Windows registry as key 'HKEY_LOCAL_MACHINE\Software\Wow6432Node\Hantek\Devices'. For each known Oscilloscope there must be created key. Name of the key must corresponds to the name of device which uses original driver from Hantek Software. And key must contains values 'VendorID' and 'ProductID'.
For example (in REAGEDI4 format):
```
[HKEY_LOCAL_MACHINE\Software\Wow6432Node\Hantek\Devices\D6081]
"VendorID"=dword:000004b5
"ProductID"=dword:00006081
"Name"="Hantek 6082BE"

[HKEY_LOCAL_MACHINE\Software\Wow6432Node\Hantek\Devices\d6cde]
"VendorID"=dword:000004b5
"ProductID"=dword:00006cde
"Name"="Hantek 6074BD"
```
## Software uploading
Some Hantek Oscilloscopes may require upload additional software to device memory (such as Hantek DSO 6082BE). These software is included in original driver usually. And can be uploaded with 'fxload' utility. Automatic uploading may be performed using Udev:
```
# Hantek Hantek6082BE
SUBSYSTEM=="usb", ACTION=="add", ENV{DEVTYPE}=="usb_device", ENV{PRODUCT}=="4b4/6081/*", RUN+="/sbin/fxload -t fx2 -I /opt/Hantek/Hantek6082BEAMD641.sys.0x17C0.hex -s /opt/Hantek/Hantek6082BEAMD641.sys.0x1290.hex -D $env{DEVNAME}"
``` 