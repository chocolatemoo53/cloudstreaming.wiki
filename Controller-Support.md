If you're running Windows Server 2022 and below with Sunshine or Parsec, initially, you cannot use controllers. You must manually add support to Windows Server. This is not included by default and must be done by the user. 

If you are having controller issues on Windows Server 2025, you just need to follow steps 1, 1.5 and 2. Patching is not required. 

# Step 1: Download the default controller drivers
[Download the Xbox 360 controller drivers from archive.org](http://web.archive.org/web/20200425215425/http://download.microsoft.com/download/6/9/4/69446ACF-E625-4CCF-8F56-58B589934CD3/Xbox360_64Eng.exe). This is a baseline driver for Windows Server to interpret controller inputs. It's a file from Microsoft themselves hosted on archive.org since it has been removed. 

# Step 1.5: Disable Xbox Controller Status Popup (Optional)
When you press the home/guide button your controller, there is a small popup which says the status of the connected controller. You can disable this as the guide button may used for other purposes, like on Steam Big Picture mode. To remove it, simply go into task manager, turn off the XboxStat task, usually located at the bottom of task manager, by right clicking and then clicking end task. Afterward, go to C:\Program Files\Microsoft Xbox 360 Accessories\ then delete the same program from the folder. Now, this popup will disappear. 

# Step 2: Download ViGEmBus
This is another driver called [ViGEmBus](https://github.com/nefarius/ViGEmBus/releases/download/v1.21.442.0/ViGEmBus_1.21.442_x64_x86_arm64.exe) which is what makes controllers work on Sunshine or Parsec. If you are using Windows Server 2025, you can simply just download the driver as is. Do not start the installer on Windows Server 2022 or below.

# Step 3: Patch ViGEmBus
[Follow the steps in this issue](https://github.com/nefarius/ViGEmBus/issues/153) to patch the software for Windows Server 2022 or below. 