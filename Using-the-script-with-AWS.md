Huge thanks to: 
https://github.com/keithvassallomt/parsec-aws-automation

The purpose of this guide is to:
* Explain how to use this script on EC2
* Allow you to install any game or app you want, regardless of the specifications needed to run it.
* Do it as cheaply as possible.
* Achieve advanced gaming features like DLSS and Ray Tracing.

This guide explains how to create a cloud server on AWS. They currently have Tesla T4 (ray tracing capable) server GPUs and AMD V520 (for multiple people) server GPUs. The recommended instance officially supported by this script is the G4DN instance type (the Tesla T4). 

You may also want to note that AWS and the NICE team created a proprietary piece of software specifically for streaming EC2 instances called NiceDCV. NiceDCV is the recommended way to stream your AWS instance.

You'll need an AWS account; it is free to register, and you do not need to select a paid support plan. 
https://console.aws.amazon.com/

# Step 1: Request a limit increase
AWS like many cloud providers, rely on you contacting them and asking for a limit increase. This is something only you can do. When requesting a limit increase, you may mention reasons like using it for a workstation. You can request a limit increase by contacting them directly on their support page. This page is linked in the navigation of the AWS console. Please make sure you make a request for spot instance and on demand instances, as you may use both, and it will help with the hassle of your initial setup process.  

# Step 2: Creating a Windows Server instance
Login to your AWS console. When you do, go to the EC2 dashboard. Make sure the region you want is selected. You can do so by checking the area at the top of the AWS console. From here, click the orange launch instance button at the top right of the screen. Then, select Windows Server in the list of options. Make sure it is the base image, not one with containers, or one for another CPU architecture (like ARM)

Then you'll want to select the "G4DN.xlarge" instance
![G4DN Image](https://raw.githubusercontent.com/keithvassallomt/parsec-aws-automation/master/images/g4dnxlarge.png)
Image provided by [TechGuru](https://github.com/keithvassallomt)

The next thing that needs configuring is your storage amount. You can choose considerable amounts (like 1TB) but keep in mind that you still must pay for this storage. The recommended amount of storage is 256 GBs. For larger libraries, 512 GBs is still affordable. When creating this volume, please make sure to uncheck "Delete on termination". 

![Storage](https://raw.githubusercontent.com/keithvassallomt/parsec-aws-automation/master/images/storage.png)
Image provided by [TechGuru](https://github.com/keithvassallomt)

Third is your instance tags. These tags are particularly important in the creation process. They help identify your instance among any other instance, even if you don't have any instances currently active. To properly set them up, you need to add a `Name` tag (that is the name of the tag). For the value of the tag, you can set anything you prefer like `GamingRig`

Finally, you need to set up your security group. This depends on what application you plan to use. As mentioned before, NiceDCV is officially supported and created by AWS. Every instance on AWS has a license, therefore it is recommended to use NiceDCV. Especially since the software is of high quality. Parsec is an option and is recommended for current users of Parsec. Finally, for the best experience across all types of instances, the best solution is Sunshine. Both Sunshine and its client (Moonlight) are open source. Not only that, but the video stream is also phenomenal with minimal video compression and a latency-less experience. This is recommended if you want to use a niche device like a Raspberry Pi. 

The ports for Sunshine are:

TCP:
```
35043, 47984, 47989, 47995, 47996, 48010 
```

UDP:
```
47998, 47999, 48000, 48010
```

The port for NiceDCV is:

TCP:
```
8443
```

![How to add ports](https://i.ibb.co/0KfgtVt/image.png)

Make the ports accessible to the internet (0.0.0.0/0), you can do so by choosing "anywhere" as shown in the screenshot above. 

Now you're ready to launch your instance, scroll past and check the review summary at the end, then click launch instance. Keep in mind, it could take up to 4 minutes for the instance to fully provision and allow you to copy your password. While selecting your instance, click connect, select the "RDP client" tab, and copy the IP address of the instance. Keep track of this IP address and save the password in your password manager. To connect, we need to get basic access through RDP. Every Windows computer comes with an RDP client. Just click the Windows flag/logo/start menu, then type RDP.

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
$DownloadScript = "https://github.com/sacelothegreat/cloudopenstream/archive/refs/heads/main.zip"  
$ArchivePath = "$ENV:UserProfile\Downloads\cloudopenstream"  
(New-Object System.Net.WebClient).DownloadFile($DownloadScript, "$ArchivePath.zip")  
Expand-Archive "$ArchivePath.zip" -DestinationPath $ArchivePath -Force
CD $ArchivePath\cloudopenstream-main | powershell.exe .\welcome.ps1  
```

AWS doesn't install GPU drivers for you, when asked, you **need** to install video drivers.  

# Step 4: Automating to save money
If you plan to use the instance only for a short term, feel free to skip the steps below. Otherwise, for long term usage, you'll want to set up automation to help save money. Courtesy of TechGuru, we can use a few AWS tools to automate our server. 

Here's what this means
* Instead of going to the console, when you're done, just shut down the server. 
* This terminates our instance and takes a "picture" of our instance. 

This picture is much cheaper than keeping our storage. 

To learn more, view the automation guide:
https://github.com/keithvassallomt/parsec-aws-automation

Important! If you want to use Sunshine or NiceDCV, you will need to stop reading the guide when you get to creating a launch template. 

If you're using Sunshine or NiceDCV, you'll want to create a network interface and assign an Elastic IP address. This way, when you start up your instance, you won't have to use a different IP address. To do this, you first go to the "network interfaces" section of the EC2 dashboard. This is located near the bottom left-hand corner (you may need to scroll). Here you'll create a new network interface. When creating one, you'll need to select that security group you created earlier. Then scroll back up and select Elastic IP addresses. Create a new IP address, a similar process to the network interfaces, and assign the Elastic IP to the network interface. Now in your launch template, just specify that every instance launched with your template should be launched with your network interface. Therefore, you don't have to worry about repairing Moonlight or connecting to a new IP address with NiceDCV. Try it out and if you encounter any problems, report it as an issue on GitHub. 