This page is an overview of the script and provides in-depth information on what it is. 

This script was forked from acceleration3's "cloudgamestream" so the most thanks goes to the original creator. 

This script is maintained by an individual and any potential contributors and therefore provided as-is, with no guarantee of updates or stability. However it is open source and used frequently. The project is licensed under the MIT license.

Most information provided by the wiki is easy to understand but can be complex. The goal is to be clear or at least easy to follow/replicate. 

# Why create a cloud computer?
A cloud computer has a variety of uses, most notably a real Windows environment that can be used to do things like editing videos or 3D modeling. There are very few companies that provide a GPU so easily or so cheaply like AWS does for example, so it's an great way to get into a project or game anywhere you are. Beyond uses in a professional setting, cloud gaming is a popular use case. Since these services provide full Windows installations, you are not tied to a specific library of games or a specific service. In some areas, cloud gaming through traditional services is also quite expensive, this allows any user to use low latency workstations that are cost effective in their area.

# Security
Security is of the utmost importance. Please report any security flaws you find as an issue. If possible, provide why this is an error or security flaw, and how to fix it, to better help contributors. All files that are downloaded are from official sources. For example, if something is hosted on a file server using only http, that's just the way it was provided to the public and contributors cannot change this fact if it's the official source of said file. When making the issue, solutions or alternatives can be provided if applicable for that scenario. If you are worried about third-parties accessing your cloud computer, review the code and make sure you only download what you know is safe. You can also change network security settings/firewall/security groups to only allow access to the needed ports and restricting connections only to the IP address(es)/traversal methods you explicitly provide. This process changes based on the cloud provider. You can also use a VPN which communicates via NAT traversal or some similar technology to provide private access only to you without public facing ports and addresses. This script only modifies the Windows firewall and most cloud providers do offer a public facing security settings panel which allows you to change ports and their sources. 

# Getting started
If you don't know where to begin, consult the AWS guide to learn more about setting up a machine there. 

Preferably you are using AWS or Google Cloud and are logged into the Administrator account. All you need to do once you are logged in is copy-paste the code below into PowerShell:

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
This prompt allows you install GPU drivers on either AWS or GCP instances. AWS does a normal install of GRID or Gaming Drivers as detailed in the AWS documentation while GCP uses an installation script provided by Google Cloud themselves. This is done via a separate script called the GPUDownloaderTool, located in the steps folder, which replaces the Parsec GPU Updater tool which was available in previous versions. 

## Audio driver prompt
This prompt asks you if you'd like to download audio drivers. If you decide to, the script will download donation-ware named VB-CABLE Virtual Audio Device, or just VB-CABLE for short. If you prefer virtual surround sound, [Razer Surround](https://rzr.to/surround-pc-download) also works but it is not the default. An exception to this is Amazon DCV, as it provides high quality surround drivers for use with the program. If you install Amazon DCV, this prompt is skipped.

VB-CABLE is donationware. If you find VB-CABLE useful, you can choose to [donate to them](http://www.vb-cable.com/). Donations are voluntary, but they help support the development of the software. If you're not in a position to donate, you can alternatively use Amazon DCV’s included sound drivers or Razer Surround.

## Streaming technology prompt
This prompt asks you what "streaming technology" you'd like to install. At the time of writing, the script supports Amazon DCV, Parsec and Sunshine. They all have pros and cons, different supported platforms, reasons to use them, etc. 

Here is a table comparing each program:

| Feature | Amazon DCV | Sunshine | Parsec |
|---|---|---|---|
| Supported devices | Desktop (Windows, MacOS (ARM, X86_x64) Linux) | Desktop (Windows (ARM, X86_64), MacOS (ARM, X86_64), Linux (ARM, X86_64), gaming consoles, RPI, Android, IOS, streaming boxes, Steam Link, FireOS tablets etc | Desktop (Windows, Mac, Debian), Android |
| Supported clouds | AWS, paid on others | Any | Any |
| Supported resolution | 4k, multiple monitors | 4k, multiple monitors | 4k, pay for multiple monitors |
| Controller support | Supported with Windows client | May need a patch | May need a patch |
| Price | Free with AWS, paid on others | Free and open source | Free with paid options |
| Support | Community | Community | Only for paid users |
| Documentation | Documentation provided | Documentation provided | Support site with info |

Sunshine is targeted more for gaming, using a lightweight client available on many gaming devices. Amazon DCV and Parsec are usually advertised as productivity solutions. Another note is that Amazon DCV works in a web browser, this is very useful for accessing on computers outside of your own as it doesn't require software. 

To use this software, it has to installed on the server and your personal computer. You can find the links for both here:
* [Amazon DCV (select client for your PC)](https://www.amazondcv.com/)
* [Parsec](https://parsec.app/downloads)
* [Moonlight (find the client download for your PC)](https://moonlight-stream.org/)

# Overview of step two
Step two installs some Windows features and does a couple of commands for quality of life. Most importantly it helps you setup automatic login which is needed for Sunshine and Parsec to automatically turn on when you turn your machine is on. You are also prompted for your time zone.

# Overview of step three
This step gives you the option to download (mostly closed sourced) software from their official sources. This step just makes things easier to get started on your cloud computer. Since this script is also for gaming, there are a few game clients. Everything will install silently and be setup just like if you did it yourself! Why have it? It's only because most people want to quickly go through the process of setting up their cloud computers. The script helps to get rid of manually going to all the links you might normally go to on a new computer. If you need more software, use [Ninite](https://ninite.com).

# Contribute your code
Like many projects on GitHub, you can contribute your code to this project. Here's the proper steps to do so:

1. Fork the script 
2. Write your code
3. Send a pull request and get approved

Contributors should make sure tutorials and/or information written as in-depth as possible, so that as many people can understand it.