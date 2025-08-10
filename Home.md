This page is an overview of the script and provides in-depth information on what it is. 

This script was forked from acceleration3's "cloudgamestream" so the most thanks goes to the original creator. 

This script is maintained by an individual and any potential contributors and therefore provided as-is, with no guarantee of updates or stability. However it is open source and used frequently. The project is licensed under the MIT license.

# Why create a cloud computer?
A cloud computer has a variety of uses, most notably a real Windows environment that can be used to do things like editing videos or 3D modeling. There are very few companies that provide a GPU so easily or so cheaply like AWS does for example, so it's an great way to get into a project or game anywhere you are. Beyond uses in a professional setting, cloud gaming is a popular use case. Since these services provide full Windows installations, you are not tied to a specific library of games or a specific service. In some areas, cloud gaming through traditional services is also quite expensive, this allows any user to use low latency workstations that are cost effective in their area. Before you start using this script, you should consult the below to find if a different service fits your use case. 

## Shadow and Paperspace

Direct cloud PC providers offer a more streamlined, "plug-and-play" experience compared to building your own setup on a platform like AWS. They often provide a complete desktop environment with a pre-installed operating system.

- Shadow: At around $30 USD a month, Shadow provides a fixed configuration featuring a GPU equivalent to a GTX 1080, eight vCores, 12 GB of RAM, and a 512 GB SSD. A key benefit is the predictable monthly cost, unlimited usage and the included Windows 10 license. The storage is also a generous size and the 1 GBPS connection is a major plus. However, the hardware is older than what you might find on other services, and there is a larger, more expensive tier at $50/month and a mid-range tier if you need better performance.

- Paperspace: While being a solid option, particularly for its powerful workstation-grade GPUs, its primary drawback is cost. Storage, for example, is significantly more expensive—up to $120/month for 2 TB compared to around $30/month on AWS if you use some cost saving practices/scripts. The price per hour for a powerful GPU like the RTX 4000 can also be higher than comparable AWS instances, and you'll be charged for a static IP address even when your machine is off. However, Paperspace does offer unlimited bandwidth and a simplified user experience. Paperspace is not a viable alternative to Shadow or using this script on AWS (or any other cloud provider) because they do not allow access to Windows for any new customers anymore. The regions of Paperspace are also limited, especially when compared to other providers.

## Pay-as-you-go system setup through this script

For those who are willing to put in a little more effort, Amazon Web Services (AWS) can provide a more powerful and cost-effective solution.

- Cost and Flexibility: The G4dn.2xlarge instance on AWS is a strong competitor. Priced at around $0.4436/hour as a spot instance (in the Oregon region), you only pay for what you use, avoiding the fixed monthly fees of services like Shadow. This model is perfect if you don't plan on using the cloud computer 24/7.

- Superior Hardware: The AWS instance offers many newer GPU (from options of NVIDIA 20-series cards up to 40-series), which unlocks features like DLSS and Ray Tracing which is not available on Shadow's boost tier. It also comes with 32 GB of RAM, more than double what Shadow offers. Storage is also fully customizable and can be upgraded easily without a separate drive.

- Operating System: AWS provides a fully licensed and updated version of Windows Server, which is a significant advantage over other services that may not offer Windows (Paperspace). 

## Cloud Gaming Services

If your primary goal is to play games and you don't need a full desktop experience, dedicated cloud gaming services are the easiest and most direct option. These services handle all the hardware and maintenance for you, but they come with their own limitations.

 - GeForce Now: Starting at $9.99/month (or a free tier with wait times), GeForce Now provides a seamless gaming experience. Its main limitations are a restricted game library and compatibility issues with certain game platforms and mods.

- Xbox Cloud Gaming: Included with a $19.99/month Game Pass Ultimate subscription, this service offers a cloud-based Xbox experience. While it's a great perk for existing Game Pass subscribers, the library is limited to Game Pass titles, and the video quality is often low.

- Amazon Luna: For $9.99/month, Luna offers a smooth experience with a limited and somewhat dated game library. Streaming is capped at 1080p. but it integrates with an Amazon Prime subscription, allowing you to play some titles you already own from partners like Ubisoft without paying extra. This also works for compatible games in you GOG library. 

These services trade control for convenience and a predictable monthly bill. If their game libraries meet your needs, they are an excellent, hassle-free way to get into cloud gaming. If you are looking to do work like video editing, 3d modeling or anything in a creative field, you will have to use a dedicated cloud PC as they give you access to a full Windows environment. This is what this script aims to help with. 

# Getting started
If you don't know where to begin, consult the AWS guide to learn more about setting up a machine there. 

Preferably you are using AWS or Google Cloud and are logged into the Administrator account. All you need to do once you are logged in is copy-paste the command below into PowerShell:

```
iex "(New-Object Net.WebClient).DownloadFile('https://is.gd/UTAo8K', '$env:UserProfile\cloudstreaming.zip'); Expand-Archive '$env:UserProfile\cloudstreaming.zip' -Force; & '$env:UserProfile\cloudstreaming\cloudstreaming-main\starthere.ps1'"
```

The command is very simple, the short URL goes to GitHub and directly downloads a zip version of the code on GitHub. It then extracts the zip and executes the first script in the process. If you want to do this process yourself, simply [visit the short link yourself](https://is.gd/UTAo8K) and extract the files. Then right click the starthere.ps1 file and open it in PowerShell. 

# Overview of step one
Step one is the most essential and important step. It gets everything you need to get your Windows Server streaming the way you want. This is namely done with a few prompts listed below. 

## Video driver prompt
The video driver prompt installs video drivers for you. With AWS, there a couple advantages to using this tool. First, you can return to the tool to update the drivers for your server. Second, it overclocks your GPU to the max frequencies that AWS recommends. Third, it licenses and installs the drivers quietly so you don't have to interact with the installation process. 

If you use Google Cloud, it simply just goes to Google's official installer script. 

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

Sunshine is targeted more for gaming, using a lightweight client available on many gaming devices. Amazon DCV and Parsec are usually advertised as productivity solutions. Another note is that Amazon DCV works in a web browser, this is very useful for accessing on computers outside of your own as it doesn't require any extra software besides a web browser. 

To use any of the streaming technologies, it has to installed on the server and your personal computer. You can find the links for both here:
* [Amazon DCV (select client for your PC)](https://www.amazondcv.com/)
* [Parsec](https://parsec.app/downloads)
* [Moonlight (find the client download for your PC)](https://moonlight-stream.org/)

# Overview of step two
Step two installs some Windows features and does a couple of commands for quality of life. Most importantly it helps you setup automatic login which is needed for Sunshine and Parsec to automatically turn on when you turn your machine is on. You are also prompted for your time zone.

# Overview of step three
This step gives you the option to download (mostly closed sourced) software from their official sources. This step just makes things easier to get started on your cloud computer. Since this script is also for gaming, there are a few game clients. Everything will install silently and be setup just like if you did it yourself! Why have it? It's only because most people want to quickly go through the process of setting up their cloud computers. The script helps to get rid of manually going to all the links you might normally go to on a new computer. If you need more software, use [Ninite](https://ninite.com).

# Security
Security is of the utmost importance. Please report any security flaws you find as an issue. If possible, provide why this is an error or security flaw, and how to fix it, to better help contributors. All files that are downloaded are from official sources. For example, if something is hosted on a file server using only http, that's just the way it was provided to the public and contributors cannot change this fact if it's the official source of said file. When making the issue, solutions or alternatives can be provided if applicable for that scenario. If you are worried about third-parties accessing your cloud computer, review the code and make sure you only download what you know is safe. You can also change network security settings/firewall/security groups to only allow access to the needed ports and restricting connections only to the IP address(es)/traversal methods you explicitly provide. This process changes based on the cloud provider. You can also use a VPN which communicates via NAT traversal or some similar technology to provide private access only to you without public facing ports and addresses. This script only modifies the Windows firewall and most cloud providers do offer a public facing security settings panel which allows you to change ports and their sources.

# Contribute your code
Like many projects on GitHub, you can contribute your code to this project. Here's the proper steps to do so:

1. Fork the script 
2. Write your code
3. Send a pull request and get approved

Contributors should make sure tutorials and/or information written as in-depth as possible, so that as many people can understand it.