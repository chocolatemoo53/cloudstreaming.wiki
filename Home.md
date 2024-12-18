This page is an overview of the script and provides in-depth information on what it is. 

This script was forked from acceleration3's "cloudgamestream" so the most thanks goes to the original creator. 

This script is maintained by an individual and any potential contributors and therefore provided as-is, with no guarantee of updates or stability. However it is open source and used frequently. The project is licensed under the MIT license.

Most information provided by the wiki is easy to understand but can be complex. The goal is to be clear or at least easy to follow/replicate. 

# Why create a cloud computer?
Some people want to cloud game but they can't due to their area or due to high latency from other services. Some can only afford to spend a monthly fee to get access to their games, even if that monthly fee adds up. Getting an Amazon Luna subscription for example is very similar to just turning on a computer/server somewhere and streaming the desktop so some people prefer to roll their own for more control, better software support or even better privacy. Cloud computers also tend to be very powerful. The use case for a cloud computer is varied. 

# Security
Security is of the utmost importance. Please report any security flaws you find as an issue. If possible, provide why this is an error or security flaw, and how to fix it, to better help contributors. All files that are downloaded are from official sources. For example, if something is hosted on a file server using only http, that's just the way it was provided to the public and contributors cannot change this fact if it's the official source of said file. When making the issue, solutions or alternatives can be provided if applicable for that scenario. If you are worried about third-parties accessing your cloud computer, review the code and make sure you only download what you know is safe. You can also change network security settings/firewall/security groups to only allow access to the needed ports and restricting connections only to the IP address(es)/traversal methods you explicitly provide. This process changes based on the cloud provider. You can also use a VPN which communicates via NAT traversal or some similar technology to provide private access only to you without public facing ports and addresses. This script only modifies the Windows firewall and most cloud providers do offer a public facing security settings panel which allows you to change ports and their sources. 

# Getting started
Anything running in the cloud and Windows Server will be fine. It could run on Windows 10 but you'd probably have no reason to use the script. 

Once you've connected successfully to your server, copy-paste the code below into PowerShell:

```
[Net.ServicePointManager]::SecurityProtocol = "tls12, tls11, tls" 
$DownloadScript = "https://github.com/chocolatemoo53/cloudstreaming/archive/refs/heads/main.zip"  
$ArchivePath = "$ENV:UserProfile\Downloads\cloudstreaming"  
(New-Object System.Net.WebClient).DownloadFile($DownloadScript, "$ArchivePath.zip")  
Expand-Archive "$ArchivePath.zip" -DestinationPath $ArchivePath -Force
CD $ArchivePath\cloudstreaming-main | powershell.exe .\welcome.ps1  
```

Thank you goes to Parsec for creating that command. It was modified to download this script, instead of the Parsec Cloud Preparation Tool. 

# Overview of step one
Step one is the most essential and important step. It gets everything you need to get your Windows Server streaming what you want. This is namely done with a few prompts like the ones below. 

## Video driver prompt
This prompt allows you install GPU drivers on either AWS or GCP instances. AWS does a normal install of GRID or Gaming Drivers as detailed in the AWS documentation while GCP uses an installation script provided by Google Cloud themselves. This is done via a separate script called the GPUDownloaderTool, located in the steps folder, which replaces the Parsec GPU Updater tool. 

## Audio driver prompt
This prompt asks you if you'd like to download audio drivers. If you decide to, the script will download donation-ware named VB-CABLE Virtual Audio Device, or VB-CABLE for short. At the time of writing, it is the one of the few audio drivers to work fully with both streaming technology which require it. An exception to this is NiceDCV, as it provides high quality surround drivers for use with the program. 

## Streaming technology prompt
This prompt asks you what "streaming technology" you'd like to install. At the time of writing, the script supports NiceDCV, Parsec and Sunshine. They all have pros and cons, different supported platforms, reasons to use them, etc. 

Here is a table comparing each program:

| Feature | NiceDCV | Sunshine | Parsec |
|---|---|---|---|
| Supported devices | Desktop (Windows, MacOS (ARM, X86_x64) Linux) | Desktop (Windows (ARM, X86_64), MacOS (ARM, X86_64), Linux (ARM, X86_64), gaming consoles, RPI, Android, IOS, streaming boxes, Steam Link, FireOS tablets etc | Desktop (Windows, Mac, Debian), Android |
| Supported clouds | AWS, paid on others | Any | Any |
| Supported resolution | 4k, multiple monitors | 4k, multiple monitors | 4k, pay for multiple monitors |
| Controller support | Supported with Windows client | May need a patch | May need a patch |
| Price | Free with AWS, paid on others | Free and open source | Free but option to pay for features |
| Support | AWS | Community support | Only for paid users |
| Documentation | Documentation provided | Documentation provided | Support site with info |

# Overview of step two
Step two is a important step, it gets the server to act closer to regular Windows. This can be seen with something like turning of shutdown reasoning. It may seem minor but the installed features and minor commands step 2 will go a long way to making it feel closer to normal Windows installation. Some of the installed features are also needed for graphics drivers on AWS.

This step can be skipped depending on the cloud provider. 

# Overview of step three
This step gives you the option to download (mostly closed sourced) software from their official sources. This step just makes things easier to get set up on your cloud computer. Since this script is also for gaming, there are a few game clients. Everything will install silently and be setup just like if you did it yourself! Why have it? It's only because most people want to quickly go through the process of setting up their cloud computers. The script helps to get rid of manually going to all the links you might normally go to on a new computer. If you need more software, use [Ninite](https://ninite.com).

This step can be skipped if the user prefers. 

# Contribute your code
Like many projects on GitHub, you can contribute your code to this project. Here's the proper steps to do so:

1. Fork the script 
2. Write your code
3. Send a pull request and get approved

Contributors should make sure tutorials and/or information written as in-depth as possible, so that as many people can understand it.