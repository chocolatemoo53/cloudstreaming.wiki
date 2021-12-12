This introduction assumes you understand the project and read the README. 

# Disclaimer 
This script is made by an individual and is provided as-is, with no guarantee of updates. The project is licensed under the MIT license, which can be found here: https://github.com/rionsears/cloudopenstream/blob/main/LICENSE 

## Security
Security is of the upmost importance. Please report any security flaws you find as an issue. Please note that the script is using a security analyzer, so please check the errors listed there before submitting an issue. 

# Downloading locally
Once you've connected successfully to your server, copy-paste the code below into PowerShell:

```
[Net.ServicePointManager]::SecurityProtocol = "tls12, tls11, tls" 
$DownloadScript = "https://github.com/rionthedeveloper/cloudopenstream/archive/refs/heads/main.zip"  
$ArchivePath = "$ENV:UserProfile\Downloads\cloudopenstream"  
(New-Object System.Net.WebClient).DownloadFile($DownloadScript, "$ArchivePath.zip")  
Expand-Archive "$ArchivePath.zip" -DestinationPath $ArchivePath -Force
CD $ArchivePath\cloudopenstream\cloudopenstream-main | powershell.exe .\starthere.ps1  
```

Then go to downloads, open the cloudopenstream folder and right-click `starthere.ps1`, then run with PowerShell.

# Overview of step one
The beginning of the script, also known as step one, is located inside the "steps" folder. Step one is not very complicated, it uses some basic code to download then install a file from the internet. All files come from their official source. There are no buckets for files managed by anyone who works on the project. 

## Video driver prompt
This prompt asks you if you would like to download GPU drivers. If you choose to, the script will download the Parsec GPU updater. Although the GPU updater is under no license, the drivers come from various sources. As previously mentioned, this updater script is only compatible with certain GPUs. Please check the compatibility listed here: 
https://github.com/parsec-cloud/Cloud-GPU-Updater#supported-gpus

## Audio driver prompt
This prompt asks you if you'd like to download audio drivers. If you decide to, the script will download donationware named VB-CABLE Virtual Audio Device, or VB-CABLE for short. At the time of writing, it is the only audio driver to work fully with each streaming technology (besides NiceDCV)

## Streaming technology prompt
This prompt asks you what "streaming technology" you'd like to install. At the time of writing, the script supports NiceDCV, Parsec and Sunshine. 

The recommend option for most people is Sunshine. You can stream your instance on many devices by choosing Sunshine. This is due to Sunshine using Moonlight to stream your computer. Moonlight is another open-source project you can find [by clicking here](https://github.com/moonlight-stream). If you choose Sunshine, you will need to input a username and password. This is to secure the settings page; it is required to use Sunshine. Do not open Sunshine before installing video drivers, as it will not function correctly. 

If you don't prefer Moonlight, you can choose Parsec. Parsec works well in most cases but is limited in the devices you can stream to. This is recommended if you don't plan to use your server on a niche device like a PS Vita. 

Finally, if you currently use an AWS instance, it is recommended to use NiceDCV. NiceDCV is made by AWS and free for all EC2 instances. However, like Parsec, it is limited in what devices you can stream to. It is still recommended if you need access to your instance over a web browser and if you need a low-latency streaming solution (like for video editing).

# Overview of step two
The middle of the script, also known as step two, is located inside the "steps" folder as well. Step two will check if you're using a Windows Server. If you aren't, a portion of step two will be skipped. If you are, it will apply needed fixes and install missing features. Afterward, the first prompt is your password. This is stored as a secured value to PowerShell. The second prompt is your time zone, this needs to be an exact name of your time zone, like "Pacific Standard Time"

# Overview of step three
The only automatic part of this step is installing Google Chrome. The rest of the software provided is entirely optional. Keep in mind that the software in step three is not open source. If you have recommendations for software, please create an issue on GitHub. Google Chrome is installed because it is the preferred browser among many people. It is in no way a sponsor by Google.

## Contribute your code
Speaking of recommendations, like many projects on GitHub, you can contribute your code to this project. 

1. Fork the script (Please fork for a reason. Forking and abandoning that fork will create unsecure copies of this script due to frequent updating to fix security issues)
2. Write your original code
3. Send a pull request and get approved