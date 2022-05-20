The purpose of this guide is to:
* Explain how to use this script on Azure
* Allow you to install any game or app you want, regardless of the specifications needed to run it.
* Do it as cheaply as possible.
* Achieve advanced gaming features like DLSS and Ray Tracing. (Depending on the instance type) 

You'll need a Microsoft account; you may already have one!
https://portal.azure.com/

Please note that recurring "Azure for Students" credits do not work with GPU VMs under Azure. However, you can convert the "Azure for Students Starter" subscription to a standard subscription.  

# Step 1: Evaluating options
Azure has a wide variety of graphics accelerated VMs. Like AWS, they do have the option to deploy a VM with a Tesla T4, but they also have the cheapest option (AMD Radeon M125, branded under NVv4). This is perfect if you're not looking to play games on your VM as this server accelerator can help with 3D rendering for software. If you're looking for the best budget option, while missing support for most games, you can select this type.

The immensely popular NC6 promo VMs are not recommended since the M60, although capable, is being phased out. Not only that, but performance can also be slow for most people's needs, considering the price of the VM. It is recommended to choose a Tesla T4 for the best value to performance ratio. 

# Step 2: Request a limit increase
If your account is in good standing and your subscription is not too new (or you converted the Azure for Students Starter subscription), you can begin to request a limit increase from Azure. However, depending on global usage of certain VM types, you may be able to launch without requesting a limit increase.  

# Step 2: Creating a Windows Server instance
Login to the Azure portal. You should see your dashboard. On the left-hand side, select the <img src="https://i.ibb.co/sRjQFKw/image.png" width="117px"></a> button then click the create button at the top left-hand side. If you see the image below, you are in the right place!

![Image of Azure VM dashboard](https://i.ibb.co/B4Rrzyg/image.png)

Now let's configure!

First, you'll need to select the correct subscription. Then give your VM a name. This will automatically create a resource group (unless you already have one for your VM), then change the region based on what's closest to you or have the VM type that you want. [Azure has many regions, so check here to see what's closest!](https://azure.microsoft.com/en-us/global-infrastructure/geographies/)

Second, for the "Image" dropdown, you'll need to select "[smalldisk] Windows Server 2019 x64 Gen 2" (you'll need to click "See all images"). This is because we want to create a small OS drive; managed disks are expensive (considering the cost of everything else). With the configuration used in this guide, storage for your entire VM will only ever cost $1 a month! (Excluding storage account costs)

Azure is unique in that it lets you configure a username and password yourself. To keep your VM secure, generate a password, (for example, using [this tool](https://bitwarden.com/password-generator/)), however, the username can be anything you'd like. To keep it simple, you can use your first name. Using the term "Administrator" for your username doesn't work as Azure considers it "reserved". 

If you have an existing Windows Server license (which is included with Azure for Students), it is highly recommended to select the "Would you like to use an existing Windows Server license?" checkbox under licensing. 

Third, you'll need to configure the OS disk. Under the "OS Disk Type" dropdown, select "Standard HDD", don't worry about speed, this drive will not be used to store games or important applications. 

Optional, although recommended, you'll want to disable "boot diagnostics" under "Monitoring" inside the "Management" tab. 

Under advanced, click "Select an extension to install" and choose the GPU driver based on your instance type. For example, the NvV4 VM type would use the AMD GPU Driver extension. 

Your VM is now ready to deploy, hit the blue "Review + create" button on the bottom left corner of the screen and deploy once all checks have finished. Congratulations, your Azure VM is not deployed and ready to be used. Before that though, you need to do one more ultimate step.  

The last step for configuration is to set up your NSG. Go to the top of your screen, where the search box is and type "Network security groups", then select the security group that was just created. 

Configuration of the security group depends on what application you plan to use. Parsec is a great option and works simply fine for most people. Parsec does not need any ports to be open. Parsec is recommended for current users or new cloud gaming users. However, it does not support the NvV4 VM type. So, for the best experience across all VMs, the best solution is Sunshine. Both Sunshine and its client (Moonlight) are open source. Not only that, but the video stream is phenomenal with minimal video compression and a latency-less experience. This is also recommended if you want to use a niche device for streaming like a Raspberry Pi. 

To set up ports for Sunshine, you need to go to the "Inbound security rules" inside your NSG and then create new rules for these ports:
 
TCP:
```
35043, 47984, 47989, 47995, 47996, 48010 
```

UDP:
```
47998, 47999, 48000, 48010
```

We are now ready to connect. To connect, we need to get basic access through RDP. Every Windows computer comes with an RDP client. Just click the Windows flag/logo/start menu, then type RDP.

![RDP client](https://i.ibb.co/RjHXSgt/image.png)

Not using Windows? There are other options for other OSes. 
[Remote Desktop app](https://apps.apple.com/us/app/microsoft-remote-desktop/id1295203466?mt=12) from Microsoft (for Mac) or Remmina (for Linux)

You can install Remmina by going to your terminal and typing...
`sudo apt install remmina`

Finally, you're now in your GPU accelerated instance. 

# Step 3: Using this script
Using this script is easy, click the start menu inside your server and click the PowerShell button on the start menu. Then copy-paste this code into the PowerShell command prompt. 

```
[Net.ServicePointManager]::SecurityProtocol = "tls12, tls11, tls" 
$DownloadScript = "https://github.com/rionthedeveloper/cloudopenstream/archive/refs/heads/main.zip"  
$ArchivePath = "$ENV:UserProfile\Downloads\cloudopenstream"  
(New-Object System.Net.WebClient).DownloadFile($DownloadScript, "$ArchivePath.zip")  
Expand-Archive "$ArchivePath.zip" -DestinationPath $ArchivePath -Force
CD $ArchivePath\cloudopenstream-main | powershell.exe .\welcome.ps1  
```

Detailed instructions and explanations can be found in the [Introduction page on the wiki.](https://github.com/chocolatemoo53/cloudopenstream/wiki/Introduction)

# Step 4: Creating a storage account
To store your current games, files, and other important stuff, you'll need to create a storage account. We will not use containers to store our data, instead we will use file shares, which are included as part of all storage accounts.  Storage accounts are significantly cheaper than a managed disk. Go to the search box and type "Storage accounts" and then create a new one. Make sure to select LRS redundancy, as it's the lowest cost redundancy. Then, under "Advanced", enable "Large file shares" under "Azure Files" to increase performance with File Shares. Once it's created, go to "Data storage" and then "File shares", then create a new file share. Once it's created, click connect, and copy the command into PowerShell. 