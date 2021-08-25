This introduction assumes you understand the project and read the README. 

As mentioned previously, check that your current use is the built-in Administrator. The user _should_ have no UAC prompts. This is important because Open-stream will crash if there is a UAC prompt. The script will let you know if you're using the built-in Administrator. 

# Disclaimer 
This script is made by an individual and is provided as-is, with no guarantee of updates. The project is licensed under the MIT license, which can be found here: https://github.com/rionsears/cloudopenstream/blob/main/LICENSE 

Support should only be provided by official developers. The best place to contact them is through Discord on their Discord servers. The correct channel for developer help would be the #open-stream channels. These servers can be found on the README. 
![Open-stream Discord channel](https://i.ibb.co/Ptd3Tcm/image.png)

# Downloading locally
Once you've connected successfully to your server, copy-paste the code below into PowerShell:

```
[Net.ServicePointManager]::SecurityProtocol = "tls12, tls11, tls" 
$DownloadScript = "https://github.com/rionthedeveloper/cloudopenstream/archive/refs/heads/main.zip"  
$ArchivePath = "$ENV:UserProfile\Downloads\cloudopenstream"  
(New-Object System.Net.WebClient).DownloadFile($DownloadScript, "$ArchivePath.zip")  
Expand-Archive "$ArchivePath.zip" -DestinationPath $ArchivePath -Force
```

Then go to downloads, open the cloudopenstream folder and right-click `starthere.ps1`, then run with PowerShell.

## Overview of step one
The beginning of the script, also known as step one, is located inside the steps folder. Step one is not very complicated, it uses some basic code to download then install a file from the internet. Any custom-made files or files without an original host are hosted through a Google Cloud Platform bucket. This bucket is hosted in multiple regions for the best possible download speeds to your server. 

### Video driver prompt
This prompt asks you if you would like to download GPU drivers. If you choose to, the script will download the Parsec GPU updater. Although the GPU updater is under no license, the drivers come from various sources. As previously mentioned, this updater script is only compatible with certain GPUs. Please check the compatibility listed here: 
https://github.com/parsec-cloud/Cloud-GPU-Updater#supported-gpus

### Audio driver prompt
This prompt asks you if you'd like to download audio drivers. If you choose to, the script will download donationware named VB-CABLE Virtual Audio Device, or VB-CABLE for short. 

### Streaming technology prompt
This prompt asks you what "streaming technology" you'd like to install. As of time of writing, the script supports NiceDCV, Parsec and Open-stream. Choosing any option will install the streaming technology for you. The recommend option for most people is Open-stream. If you don't prefer that, you can choose Parsec. However, if you currently use an AWS instance or have a NiceDCV license, it is recommended to use that instead. 

## Overview of step two
The middle of the script, also known as step two, is located inside the steps folder as well. Step two will check if you're using a Windows Server. If you are, a portion of step two will be skipped. The first prompt is your password. This is stored as a secured value to PowerShell. The second prompt is your time zone, this needs to be an exact name of your time zone, like "Pacific Standard Time"

## Overview of step three
The only automatic part of this step is installing Google Chrome. The rest of the software provided is entirely optional. Keep in mind that the software in step three is not open-source. If you have recommendations for software, please create an issue on GitHub.

## Contribute your code
Speaking of recommendations, like many projects on GitHub, you can contribute your code to this project. 

1. Fork the script
2. Write your original code
3. Send a pull request and have it be approved