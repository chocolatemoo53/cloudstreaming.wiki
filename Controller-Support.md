If you're running Windows Server and using Sunshine, initally, you cannot use controllers. You must manually add support to Windows Server. This is not condoned by the script and this is just a link to the steps you need to do. However, this process does work if you need the functionality, it's just not included by default. 

# Step 1: Download the default controller drivers
[Download the Xbox 360 controller drivers from archive.org](http://web.archive.org/web/20200425215425/http://download.microsoft.com/download/6/9/4/69446ACF-E625-4CCF-8F56-58B589934CD3/Xbox360_64Eng.exe). This is a baseline driver for Windows Server to interpret controller inputs. It's a file from Microsoft themselves hosted on archive.org since it has been removed. 

# Step 2: Install ViGEmBus
Install the piece of softare called [ViGEmBus](https://github.com/nefarius/ViGEmBus/releases), the latest release is fine. 

# Step 3: Patch ViGEmBus
[Follow the steps in this issue](https://github.com/nefarius/ViGEmBus/issues/153) to install the driver for Sunshine on Windows Server. There is a step (step 5) which will depend on what version of the driver you are trying to install. The latest version has a different random string (the one on the issue is 5215C05) so make sure to adapt step 5 with the string you get when you extract the file. 