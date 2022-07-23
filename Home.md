This script is made by an individual and is provided as-is, with no guarantee of updates. The project is licensed under the MIT license. This page is an overview of the script and provides in-depth information on how to use it. It assumes you understand the project based on it's README. Contributors should make sure the tutorial and information they write is as easy to understand as possible, so that as many people can understand it. This script is meant for people who don't understand much about the cloud (or even computers) and it also allows you to reverse any step. Nothing in this script is permanent. If you need help reversing a step you don't want, make an issue on GitHub.  

Keep in mind, this script was made for other uses than gaming. Your use case always changes based on what you need. Sometimes, you may only need a workstation and only need access to it for a couple of hours each week. This may be because you are travelling and your computer is at home, doesn't have the equipment you need, or your home internet may be too slow to stream your computer. Cloud computers provide easy access to powerful computers, for a wide range of people, and in some cases, are affordable for long term use. This script is open and allows anybody, even someone in a commercial setting, to setup a cloud machine. Due to the script's flexibility, it can be ran on multiple cloud computers and automated to save time. 

# Security
Security is of the utmost importance. Please report any security flaws you find as an issue. Please note that the script is using a security analyzer, so please check the errors listed there before submitting an issue. If possible, provide why this is an error or security flaw, and how to fix it, to better help contributors. All files that are downloaded are from official sources. If something is hosted on an non-secure file server, that's just the way it was provided to the public, and contributors cannot change this fact. If possible, solutions or alternatives can be provided. If you are worried about third-parties accessing your cloud computer, you can change network security settings to only allow access to the needed ports by restricting connections only to the IP address you provide. This process changes based on the cloud provider. 

# Getting started
Any GPU is supported, the same goes for the cloud provider and Windows OS. However, that doesn't guarantee all features and automatic parts of this script will work correctly on your setup. If the server's operating system is a version of Windows Server, the script will work perfectly. The guides that are included in this wiki, like for AWS, are the officially supported set ups for this script and have been tested on real cloud server, therefore making them guaranteed to work with the script. When launching a server, make sure that you are running Windows Server 2019. If you can only select newer versions, like 2022, it will still work, but it hasn't been officially tested. 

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

Thank you goes to Parsec for creating that command. It was modified to download this script, instead of the Parsec Cloud Preparation Tool. 

# Overview of step one
The beginning of the script, also known as step one, is located inside the "steps" folder. Step one is not very complicated, it uses some basic code to download then install a file from the internet. All files come from their official source. There are no buckets for files managed by anyone who works on the project. 

## Video driver prompt
This prompt asks you if you would like to download GPU drivers. If you choose to, the script will download the Parsec GPU updater. Although the GPU updater is under no license, the drivers come from various sources. As previously mentioned, this updater script is [only compatible with certain server GPUs](https://github.com/parsec-cloud/Cloud-GPU-Updater#supported-gpus).

## Audio driver prompt
This prompt asks you if you'd like to download audio drivers. If you decide to, the script will download donation-ware named VB-CABLE Virtual Audio Device, or VB-CABLE for short. At the time of writing, it is the only audio driver to work fully with each streaming technology (besides NiceDCV)

## Streaming technology prompt
This prompt asks you what "streaming technology" you'd like to install. At the time of writing, the script supports NiceDCV, Parsec and Sunshine. 

The recommended option for most people is Sunshine. You can stream your instance on many devices by choosing Sunshine. This is due to Sunshine using Moonlight to stream your computer. Moonlight is another open-source project you can find [by clicking here](https://github.com/moonlight-stream). If you choose Sunshine, you will need to input a username and password. This is to secure the settings page and it is required to use Sunshine. Do not open Sunshine before installing video drivers, as it will not function correctly. 

Important! It is to note that occasionally the gamepad driver fails to download correctly, although this seems rare. Please visit the official VIGEMBUS source to download a copy if gamepad support is not functioning correctly on your cloud computer. 

If you don't prefer Moonlight, you can choose Parsec. Parsec works well in most cases but is limited to the devices you can stream to. This is recommended if you don't plan to use your server on a niche device like a PS Vita. 

Finally, if you currently use an AWS instance, it is recommended to use NiceDCV. NiceDCV is made by AWS and free for EC2 instances. However, like Parsec, it is limited in what devices you can stream to. It is still recommended if you need access to your instance over a web browser and if you need a low latency streaming solution (like for video editing).

# Overview of step two
Step two will check if you're using a Windows Server. If you aren't, a portion of step two will be skipped. If you are, it will apply needed fixes and install missing features. Sometimes applications don't work if features are missing from Windows, which in the case with Windows Server, is quite a few features. Afterward, the first prompt is your password. It doesn't have to be auto-generated, it's just common for cloud providers to auto-generate the password for you. This is stored as a secured value to PowerShell and then passed onto the registry. The second prompt is your time zone, this needs to be an exact name of your time zone, like "Pacific Standard Time"

# Overview of step three
This step gives you the option to download (mostly closed sourced) software from their official sources. This step just makes things easier to get set up on your cloud computer. Since this script is also for gaming, there are a few game clients. Everything will install silently and be setup just like if you did it yourself!

# Contribute your code
Like many projects on GitHub, you can contribute your code to this project. Here's the proper steps to do so:

1. Fork the script 
2. Write your code
3. Send a pull request and get approved

Side-note: Please fork for a reason. Forking and abandoning that fork will create old copies of this script and someone can accidentally download your old fork. This may cause security issues. For example, when you forked, there may have been a security-based problem, that was fixed post-forking. It also can contain bugs that are fixed on the most recent version, but not your fork. 