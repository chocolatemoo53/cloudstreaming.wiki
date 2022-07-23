This introduction assumes you understand the project and read the README. 

# Disclaimer 
This script is made by an individual and is provided as-is, with no guarantee of updates. The project is licensed under the MIT license.

## Security
Security is of the utmost importance. Please report any security flaws you find as an issue. Please note that the script is using a security analyzer, so please check the errors listed there before submitting an issue. 

# Getting started
Any GPU is supported and the same goes for the cloud provider. If the server's operating system is a version of Windows Server, the script will work perfectly. The guides that are included in this wiki like for AWS and Azure are the officially supported set ups for this script and have been tested on real cloud server, therefore making them guaranteed to work with the script. When launching a server, make sure that you are running Windows Server 2019. If you can only select newer versions, like 2022, it will still work, but it hasn't been officially tested. 

This script is meant for people who don't understand much about the cloud (or even computers) and it also allows you to reverse any step. Nothing in this script is permanent. If you need help reversing a step you don't want, make an issue on GitHub. 

# Downloading locally
Once you've connected successfully to your server, copy-paste the code below into PowerShell:

```
[Net.ServicePointManager]::SecurityProtocol = "tls12, tls11, tls" 
$DownloadScript = "https://github.com/sacelothegreat/cloudopenstream/archive/refs/heads/main.zip"  
$ArchivePath = "$ENV:UserProfile\Downloads\cloudopenstream"  
(New-Object System.Net.WebClient).DownloadFile($DownloadScript, "$ArchivePath.zip")  
Expand-Archive "$ArchivePath.zip" -DestinationPath $ArchivePath -Force
CD $ArchivePath\cloudopenstream-main | powershell.exe .\welcome.ps1  
```

Thank you goes to Parsec for creating that command, it was modified to download this script, instead of the Parsec Cloud Preparation Tool. 

# Overview of step one
The beginning of the script, also known as step one, is located inside the "steps" folder. Step one is not very complicated, it uses some basic code to download then install a file from the internet. All files come from their official source. There are no buckets for files managed by anyone who works on the project. 

## Video driver prompt
This prompt asks you if you would like to download GPU drivers. If you choose to, the script will download the Parsec GPU updater. Although the GPU updater is under no license, the drivers come from various sources. As previously mentioned, this updater script is only compatible with certain GPUs. Please check the compatibility listed here: 
https://github.com/parsec-cloud/Cloud-GPU-Updater#supported-gpus

## Audio driver prompt
This prompt asks you if you'd like to download audio drivers. If you decide to, the script will download donationware named VB-CABLE Virtual Audio Device, or VB-CABLE for short. At the time of writing, it is the only audio driver to work fully with each streaming technology (besides NiceDCV)

## Streaming technology prompt
This prompt asks you what "streaming technology" you'd like to install. At the time of writing, the script supports NiceDCV, Parsec and Sunshine. 

The recommended option for most people is Sunshine. You can stream your instance on many devices by choosing Sunshine. This is due to Sunshine using Moonlight to stream your computer. Moonlight is another open-source project you can find [by clicking here](https://github.com/moonlight-stream). If you choose Sunshine, you will need to input a username and password. This is to secure the settings page and it is required to use Sunshine. Do not open Sunshine before installing video drivers, as it will not function correctly. 

Important! When installing Sunshine, it will need the gamepad driver to function correctly. It will install the Xbox 360 Accessories driver first, which will need you to interact with its installer. Afterward, everything will set up silently/without user intervention. 

If you don't prefer Moonlight, you can choose Parsec. Parsec works well in most cases but is limited to the devices you can stream to. This is recommended if you don't plan to use your server on a niche device like a PS Vita. 

Finally, if you currently use an AWS instance, it is recommended to use NiceDCV. NiceDCV is made by AWS and free for EC2 instances. However, like Parsec, it is limited in what devices you can stream to. It is still recommended if you need access to your instance over a web browser and if you need a low latency streaming solution (like for video editing).

# Overview of step two
The middle of the script, also known as step two, is located inside the "steps" folder as well. Step two will check if you're using a Windows Server. If you aren't, a portion of step two will be skipped. If you are, it will apply needed fixes and install missing features. Afterward, the first prompt is your password. This is stored as a secured value to PowerShell. The second prompt is your time zone, this needs to be an exact name of your time zone, like "Pacific Standard Time"

# Overview of step three
This step automatically downloads (mostly closed sourced) software from their official sources. This step just makes things easier to get set up. 

## Contribute your code
Speaking of recommendations, like many projects on GitHub, you can contribute your code to this project. Here's the proper steps to do so:

1. Fork the script (Please fork for a reason. Forking and abandoning that fork will create vulnerable copies of this script due to frequent updating to fix security issues)
2. Write your original code
3. Send a pull request and get approved