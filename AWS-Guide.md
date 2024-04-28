Huge thanks to: 
https://github.com/keithvassallomt/parsec-aws-automation

The purpose of this guide is to:
* Explain how to use this script on EC2.
* Allow you to install any game or app you want, on a powerful system capable of most tasks.
* Do it as cheaply as possible.
* Achieve advanced features like DLSS and Ray Tracing.

This guide explains how to create a cloud server on AWS. The instance recommended by this script is the G4DN instance type (the Tesla T4). However, the best possible way to stream depends on your needs. For example, if you want more power, you can choose G5 instances. 

You may also want to note that AWS and the NICE team created a proprietary piece of software specifically for streaming EC2 instances called NiceDCV. NiceDCV is the recommended way to stream AWS but it's not the only way. 

First, you'll need an AWS account; it is free to register and you do not need to select a paid support plan: https://console.aws.amazon.com/

# Step 1: Request a limit increase
AWS like many cloud providers rely on you contacting them and asking for a limit increase. This is something only you can do. To do so, open the "Service Quotas" dashboard by searching for it. 

![Screenshot showing service quotas in search](https://user-images.githubusercontent.com/54446699/234097321-dc5b60cf-f8fc-49f6-8ce5-ccee9834a6b4.png)

Then go to AWS Services and search for EC2 and select "Amazon Elastic Compute Cloud (Amazon EC2)" 

Inside here, search for "G" and then select "All G and VT Spot Instance Requests" where you can then press "Request quota increase" to begin the process. From here, specify that you want four vCPUs. This limit can be larger but four is the minimum. 

![Search results](https://user-images.githubusercontent.com/54446699/234097923-488df3c9-c17a-4a25-9ee9-0b053fc392b4.png)

AWS may close your support case but don't worry, just reopen the case and specify your reasoning for wanting the limit increase. When you reopen it, you may mention reasons like using it for a workstation. Make sure to mention what region! 

# Step 2: Creating a Windows Server instance
Once your request has been fufilled, go to the EC2 dashboard. Make sure the region you want is selected. 

The region you want **can** be different from what you're close to. For example, Northern California (us-west-1) has spot instances but nearby Oregon has spot instances which are not only cheaper but also have G5 instances. You'll want to evaluate the best option for you by going to [the spot instance pricing page on AWS](https://aws.amazon.com/ec2/spot/pricing/).

Then click the orange "Launch instances" button on the top right of the screen. You'll then brought to the launch an instance screen. 

Under name and tag, click "Add additonal tags" then type in the name of your instance, and select "Volumes" under "Resource types" which will name the instance whatever you put there. 

![Demonstration of proper tagging](https://user-images.githubusercontent.com/54446699/234099422-f268b842-fa95-4051-ae1f-59d66bfd9037.png)

Under image, select Windows. Keep in mind, this not Windows 10, instead Windows Server, which does not work with Game Pass games or the Microsoft Store. You can import Windows 10 into EC2 but most people don't need to. 

Then you'll want to select the "G4DN.xlarge" instance type.

![Image showing GD4N selected](https://user-images.githubusercontent.com/54446699/234100701-4abbc76d-d303-4f51-ba49-3d66a264c64a.png)

Underneath key pair (login), create a new key pair, this is used for getting the "Administrator" password.
 
![Key pair screen](https://user-images.githubusercontent.com/54446699/234100218-a19a79df-76f1-42d4-8ae3-3ebbbcf9bc48.png)

Next, you need to set up your security group (like a firewall). This depends on what application you plan to use to stream. As mentioned before, NiceDCV is officially supported and created by AWS. It is very similar to Parsec and like Parsec, it can only stream the desktop. It can also stream your desktop to a web browser. Every instance on AWS has a license as well. 

The ports for Sunshine are:

TCP:
`35043`
`47984`
`47989` 
`47995` 
`47996` 
`48010` 

UDP:
`47998`
`47999`
`48000`
`48010`

The port for NiceDCV is:

TCP:
`8443`

Parsec does not need any ports open.

To edit the security group, select the edit button 

![Edit button](https://user-images.githubusercontent.com/54446699/234102235-41b075ef-cdc0-4fd5-b0fa-e1842e49b9df.png)

Then select "Add security group rule" and add your ports in. The image below is an example, do this for all ports that need to be opened.
 
![Port example](https://user-images.githubusercontent.com/54446699/234102625-63ccc828-aa36-4b32-b1bc-df9f3409230d.png)

The next thing that needs configuring is your storage amount. You can choose considerable amounts (like 1TB) but keep in mind that you still must pay for this storage. The recommended amount of storage is 256 GBs. For larger libraries, 512 GBs is still affordable. When creating this volume, please make sure to uncheck "Delete on termination" by selecting the blue "advanced" link on the top right hand corner. Below is an image highlighted of the things you need to click or configure. **You'll also want to change the volume type to GP3**. 

![Highlighted image of storage settings](https://user-images.githubusercontent.com/54446699/234103343-7defdffc-2e70-4012-9fb3-0f6b4f01e3b9.png)

Finally under "Advanced details" which you need to click to get open, check the box to turn on spot instances. 

![Request spot instances checked](https://user-images.githubusercontent.com/54446699/234109996-e90d969c-46f8-42f1-ae22-8c16c6ff1b9f.png)

Now you're ready to launch your instance, under the summary on the right hand side, you should see something similar to the image below and the button to launch the instance.

![Summary](https://user-images.githubusercontent.com/54446699/234104476-91d6b8e8-7d6e-4f66-963f-fbdf2c8fae78.png)

When you are ready and verified everything, click "launch instance" to start provisioning the server. Keep in mind, it could take up to 4 minutes for the instance to fully provision and allow you to copy your password. While selecting your instance, click connect, select the "RDP client" tab, and copy the IP address of the instance. Keep track of this IP address and save the password in your password manager. To connect, we need to get basic access through RDP. Every Windows computer comes with an RDP client. Just click the Windows flag/logo/start menu, then type RDP.

![RDP client](https://i.ibb.co/RjHXSgt/image.png)

Not using Windows? There are other options for other OSes. For example, there is the [Remote Desktop app from the App Store](https://apps.apple.com/us/app/microsoft-remote-desktop/id1295203466?mt=12) from Microsoft (for Mac) or Remmina (for Linux)

You can install Remmina by going to your terminal and typing...
`sudo apt install remmina`

Finally, you're now in your GPU accelerated instance. 

# Step 3: Using this script
Click the start menu inside your server and click the PowerShell button on the start menu. Then copy-paste this code into the PowerShell command prompt. Please skip using Parsec to install video drivers, as that is the next step. 

```
[Net.ServicePointManager]::SecurityProtocol = "tls12, tls11, tls" 
$DownloadScript = "https://github.com/chocolatemoo53/cloudstreaming/archive/refs/heads/main.zip"  
$ArchivePath = "$ENV:UserProfile\Downloads\cloudstreaming"  
(New-Object System.Net.WebClient).DownloadFile($DownloadScript, "$ArchivePath.zip")  
Expand-Archive "$ArchivePath.zip" -DestinationPath $ArchivePath -Force
CD $ArchivePath\cloudstreaming-main | powershell.exe .\welcome.ps1  
```

Some important notes when going through the script:

If you're using Sunshine, and sometimes Parsec, you will need to say yes to the headless display/monitor. 

**If you're using NiceDCV, you do not need to setup automatic login.**

With NiceDCV, you can connect to any account on the server and use its credentials when connecting to your instance. 

# Step 4: Video drivers
With AWS, you can skip using the Parsec tool to install drivers. As AWS says "[GRID] drivers are certified to provide optimal performance for professional visualization applications that render content such as 3D models or high-resolution videos. You can configure GRID drivers to support two modes. Quadro Virtual Workstations provide access to four 4K displays per GPU. GRID vApps provide RDSH App hosting capabilities." and "[Gaming] drivers contain optimizations for gaming and are updated frequently to provide performance enhancements. They support a single 4K display per GPU."

[Source: AWS Docs](https://docs.aws.amazon.com/AWSEC2/latest/WindowsGuide/install-nvidia-driver.html)

Therefore, you should choose which you'd like install based on your usage of the machine. First, go to the IAM management console, then security credentials and create an access key using the orange button.

![Screenshot of access keys dashboard](https://user-images.githubusercontent.com/54446699/234092866-8e8132af-ea87-4992-8fa5-a0054d6513e3.png)

You'll need these access keys later so save these somewhere safe! If you loose them, you will have to make a new set.

Open a text editor like Notepad or Word and copy the text below. Fill this in your keys from earlier. You'd have to keep this text in the exact format below or it will not work!

```
Set-AWSCredential `
                 -AccessKey ACCESSKEY `
                 -SecretKey SECRETKEY `
                 -StoreAs default
```

Then go into your instance, open PowerShell as an admin and paste it in. This will grant access to S3 for PowerShell, which is used in the next step to grab drivers. In order to download them, just copy the command below into PowerShell and follow the instructions for how to install them. You only need one of these drivers.

For gaming drivers:
```
$Bucket = "nvidia-gaming"
$KeyPrefix = "windows/latest"
$LocalPath = "$home\Desktop\NVIDIA"
$Objects = Get-S3Object -BucketName $Bucket -KeyPrefix $KeyPrefix -Region us-east-1
foreach ($Object in $Objects) {
    $LocalFileName = $Object.Key
    if ($LocalFileName -ne '' -and $Object.Size -ne 0) {
        $LocalFilePath = Join-Path $LocalPath $LocalFileName
        Copy-S3Object -BucketName $Bucket -Key $Object.Key -LocalFile $LocalFilePath -Region us-east-1
    }
}
```

Then install the drivers by going to your desktop and selecting the Nvidia folder then installing the driver file from there. Then go back to PowerShell again to run a command to register that driver. 

```
New-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\nvlddmkm\Global" -Name "vGamingMarketplace" -PropertyType "DWord" -Value "2"
Invoke-WebRequest -Uri "https://nvidia-gaming.s3.amazonaws.com/GridSwCert-Archive/GridSwCertWindows_2021_10_2.cert" -OutFile "$Env:PUBLIC\Documents\GridSwCert.txt"
```

For GRID drivers:
This process is similar to the gaming drivers, keep in mind GRID drivers also support four 4K displays with something like NiceDCV. 

Open PowerShell, put in this command:

```
$Bucket = "ec2-windows-nvidia-drivers"
$KeyPrefix = "latest"
$LocalPath = "$home\Desktop\NVIDIA"
$Objects = Get-S3Object -BucketName $Bucket -KeyPrefix $KeyPrefix -Region us-east-1
foreach ($Object in $Objects) {
    $LocalFileName = $Object.Key
    if ($LocalFileName -ne '' -and $Object.Size -ne 0) {
        $LocalFilePath = Join-Path $LocalPath $LocalFileName
        Copy-S3Object -BucketName $Bucket -Key $Object.Key -LocalFile $LocalFilePath -Region us-east-1
    }
}
```

Then install the drivers by going to your desktop and selecting the Nvidia folder then installing the driver file from there.

Afterward, you can disable the licensing page on the control panel with this command:

```
New-Item -Path "HKLM:\SOFTWARE\NVIDIA Corporation\Global" -Name GridLicensing
New-ItemProperty -Path "HKLM:\SOFTWARE\NVIDIA Corporation\Global\GridLicensing" -Name "NvCplDisableManageLicensePage" -PropertyType "DWord" -Value "1"
```

Depending on your instance type, you can optimize the power of the GPU to get the best performance. Using PowerShell, use either command based on what instance type you selected. 

For G4 instances: 
```
cd "C:\Windows\System32\DriverStore\FileRepository\nvgrid*\"
.\nvidia-smi -ac "5001,1590"
```

For G5 instances: 
```
cd "C:\Windows\System32\DriverStore\FileRepository\nvgrid*\"
.\nvidia-smi -ac "6250,1710"
```

Sunshine wants HAGs to be so it's better to turn it on in Windows Settings. 

![HAGs setting on](https://github.com/chocolatemoo53/cloudstreaming/assets/54446699/14b798b7-888f-48fa-b613-b6b24eea05a5)

[Picture Source](https://obsproject.com/wiki/How-to-disable-Windows-10-Hardware-GPU-Scheduler)

Now you can test your chosen stream tech. Simply logout of RDP and connect to your instance through whatever way you chosen. If it's through Sunshine, you can open the Sunshine dashboard at localhost:47990. Then go to Moonlight and connect to your IP address (at least for now), then on the Sunshine dashboard, select the PIN tab and input the PIN seen on Moonlight. Restart the server and connect to desktop. If you see a black screen when connecting, that means there needs to be a display set up. This is why you need to set up the headless display option. If you see your screen but cannot interact with it, it's most likely because the display is set like a secondary monitor. Simply press Windows Key and P or Command and P then use the UP arrow once or DOWN arrow twice and hit enter. At some point, your display will become usable. 

The AWS Docs linked above have much more information if needed. Otherwise, this is all you need to get video drivers working. 

You can now turn off your instance by shutting down within Windows. Make sure to check if your storage is still there in the AWS dashboard. 

# Step 5: Making storage cheaper
Plan to only use your server temporarily (like a couple days before never using it again)? You may not need these next steps. For everyone else, this saves considerable amounts of money! Please consider setting this up. 

Initially, this section contained a Lambda function by TechGuru, which simply took a snapshot of your storage because it was cheaper than keeping a volume on AWS active. The problem is, snapshots, are still quite expensive. There is a better option. The solution is to use a "cold hard drive" which is extremely cheap and a different Lambda function created just for this guide. The cold HDD is really slow though, so you cannot store games or other things without it feeling miserable but you can still use them for their cost benefits. 

The process/idea is this: first, you install your stuff onto regular GP3 EBS storage. Average storage, pretty good for most games or other activities. Afterward, you turn off your instance and the script will convert the GP3 storage into a snapshot. Instead of just keeping a snapshot though, it takes your snapshot and then converts it into a hard drive. Then deletes the snapshot. According to AWS, ["You incur charges based on the size of your snapshot and the length of time that you keep the snapshot."](https://repost.aws/knowledge-center/ebs-snapshot-billing) therefore, the cost should be relatively low since we aren't keeping the snapshot for long at all. 

You might ask why you need a snapshot to do this process. The reason why it creates a temporary snapshot is because your GP3 volume cannot be natively transferred to a different volume type. The snapshot is there to take a point in time "picture" of your data which can then be transferred over to a different volume type. The snapshot is just a handler of data, you can just delete it and the data is stored onto a different drive for whenever you need it again. 

First, create a Lambda function to convert the GP3 storage into a cold HDD whenever the instance is terminated. 

```
import boto3
import botocore

instance_name = 'Workstation'
instance_region = 'us-west-2'

def lambda_handler(event, context):
    ec2 = boto3.client('ec2')
    
    # Connect to region
    ec2 = boto3.client('ec2',region_name=instance_region)
    res_client = boto3.resource('ec2', region_name=instance_region)
    
    # Get all available volumes    
    volumetodelete = ec2.describe_volumes(Filters=[{'Name': 'status', 'Values': ['available']},
                                        {'Name': 'tag:Name', 'Values': [instance_name]}])['Volumes']

        # Create a snapshot of the GP3 volume
        snapshot_response = ec2.create_snapshot(VolumeId=volumetodelete, Description=f"Snapshot for {instance_name}")
        snapshot_id = snapshot_response['SnapshotId']
        
        # Wait for the snapshot to be completed
        ec2.get_waiter('snapshot_completed').wait(SnapshotIds=[snapshot_id])
        
        print(f'Snapshot {snapshot_id} created.')
        
        # Create a COLD HDD (sc1) volume from the snapshot
        cold_hdd_response = ec2.create_volume(
            SnapshotId=snapshot_id,
            VolumeType='sc1',
            AvailabilityZone=volume['AvailabilityZone'],
            TagSpecifications=[
                {
                    'ResourceType': 'volume',
                    'Tags': [
                        {
                            'Key': 'Name',
                            'Value': instance_name
                        },
                    ]
                },
            ]
        )
        cold_hdd_volume_id = cold_hdd_response['VolumeId']
        
        print(f'New sc1 volume {cold_hdd_volume_id} created.')
        
        # Tag the COLD HDD volume with the instance's name
        ec2.create_tags(Resources=[cold_hdd_volume_id], Tags=[{'Key': 'Name', 'Value': instance_name}])
        
        # Delete the snapshot and GP3 volume
        ec2.delete_snapshot(SnapshotId=snapshot_id)
        print(f'Snapshot {snapshot_id} deleted.')
        ec2.delete_volume(VolumeId=gp3_volume['VolumeId'])
        print(f'GP3 volume {gp3_volume["VolumeId"]} deleted.')
```

Now, go to the "General configuration" tab and click on edit.

![General configuration tab](https://github.com/chocolatemoo53/cloudstreaming/assets/54446699/b76e69f3-6fa9-43ba-9489-d675457b0bb4)

First, you'll want to change the timeout to the max time which is 15 minutes. 

Then, select your role at the bottom with the "View the xxxxxxx-role-xxxx role on the IAM console". and add the **AmazonEC2FullAccess** permission with "Add permissions" button at the top right. This will allow the function to manage your EC2 instance.

Now, go to EventBridge by searching for it in the console and select your region. Create a new rule on the right hand side, with any name and description, and click next. It will ask you for a event pattern, select EC2 as the service, event type as "EC2 State-change Notifaction" then specific state(s) as terminated. Under targets, go to select target type and select Lambda. Choose your ConvertGP3toHDD function. This will appear in the Lambda dashboard. 

Now, you need to "test" it, which will do the actual process the script is meant to do. Click on the test tab and then select invoke in the top right corner. Your logs should essentially say what the images says. 

![Lambda logs](https://github.com/chocolatemoo53/cloudstreaming/assets/54446699/cc24ff1a-dcda-436d-b5c3-0bb70d426d14)

## Step 5.5: Automating instance start/setup

Technically, the above step won't work that the absolute best if you don't set this up, but it is still optional if you're not looking to run a script on your local computer to make the instance startup easier. AKA not going directly to AWS to start up your instance. 

[Now install AWS onto your computer](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) and use essentially the same process as when you installed the video drivers, except you'll only use the same credentials. Instead, type in aws configure in your terminal and configure the CLI using the prompts there. The output can be json. 

![AWS configure terminal](https://github.com/chocolatemoo53/cloudstreaming/assets/54446699/bffba7c0-04b1-4643-bd97-8c0c97adb719)

Image by [TechGuru](https://github.com/keithvassallomt/parsec-aws-automation#creating-the-automation-script)

This part depends on your computer, if you're using Windows, you can use this script:

For **Windows**

```
$INSTANCE_NAME = 'yourinstancename'
$TARGET_INSTANCE_TYPE = 'yourinstancetype'  # You'll want to put the literal name like "g5.xlarge" 
$SECURITY_GROUP_ID = 'sg-xxxxxxxxxxxxxx'  # Specify the desired security group ID
$REGION = 'yourinstanceregion'  # Specify your AWS region

# Get the volume ID for the instance
$VOLUME_ID = (aws ec2 describe-volumes --filters "Name=tag:Name,Values=$INSTANCE_NAME" `
    "Name=status,Values=available" "Name=volume-type,Values=sc1" `
    --query "Volumes[0].VolumeId" --output text --region $REGION)

if (-not $VOLUME_ID -or $VOLUME_ID -eq "None") {
    Write-Output "Error: Unable to retrieve valid volume ID for the specified instance name."
    exit 1
}

# Create a snapshot of the volume
$SNAPSHOT_ID = (aws ec2 create-snapshot --volume-id $VOLUME_ID --description "Snapshot for AMI" `
    --query "SnapshotId" --output text --region $REGION)

# Wait for the snapshot to be completed
aws ec2 wait snapshot-completed --snapshot-ids $SNAPSHOT_ID --region $REGION

# Register an AMI from the snapshot
$AMI_ID = (aws ec2 register-image --block-device-mappings "[{\"DeviceName\":\"/dev/sda1\",\"Ebs\":{\"SnapshotId\":\"$SNAPSHOT_ID\",\"VolumeType\":\"gp3\",\"DeleteOnTermination\":false}}]" `
    --name "AMI for $INSTANCE_NAME" --description "AMI created from cold HDD snapshot" `
    --architecture x86_64 --root-device-name "/dev/sda1" --query "ImageId" --output text --region $REGION)

Write-Output "AMI $AMI_ID registered from snapshot $SNAPSHOT_ID"

# Request a Spot instance with specified parameters
$REQUEST_ID = (aws ec2 request-spot-instances --instance-count 1 --type "one-time" `
    --launch-specification "{\"ImageId\":\"$AMI_ID\",\"InstanceType\":\"$TARGET_INSTANCE_TYPE\",\"SecurityGroupIds\":[\"$SECURITY_GROUP_ID\"]}" `
    --query "SpotInstanceRequests[0].SpotInstanceRequestId" --output text --region $REGION)

Write-Output "Spot instance requested with ID: $REQUEST_ID"

# Wait for the Spot instance request to be fulfilled
aws ec2 wait spot-instance-request-fulfilled --spot-instance-request-ids $REQUEST_ID --region $REGION

# Get the Spot instance ID
$INSTANCE_ID = (aws ec2 describe-spot-instance-requests --spot-instance-request-ids $REQUEST_ID `
    --query "SpotInstanceRequests[0].InstanceId" --output text --region $REGION)

Write-Output "Spot instance $INSTANCE_ID launched from AMI $AMI_ID with instance type $TARGET_INSTANCE_TYPE, gp3 volume, and security group $SECURITY_GROUP_ID"

# Tagging the launched instance with the specified name tag
aws ec2 create-tags --resources $INSTANCE_ID --tags Key=Name,Value=$INSTANCE_NAME --region $REGION

# Tagging the storage with the specified name tag
aws ec2 create-tags --resources $GP3VOLUME_ID --tags Key=Name,Value=$INSTANCE_NAME --region $REGION

Write-Output "Tags added to the launched instance and storage."

Write-Output "Deleting cold HDD, AMI, and snapshot..."
aws ec2 deregister-image --image-id $AMI_ID --region $REGION
aws ec2 delete-snapshot --snapshot-id $SNAPSHOT_ID --region $REGION
aws ec2 delete-volume --volume-id $VOLUME_ID --region $REGION
```

For **Linux/MacOS**

```
#!/bin/bash

INSTANCE_NAME='yourinstancename'
TARGET_INSTANCE_TYPE='yourinstancetype' # You'll want to put the literal name like "g5.xlarge" 
SECURITY_GROUP_ID='sg-xxxxxxxxxxxxxx'  # Specify the desired security group ID
REGION='yourinstanceregion'  # Specify your AWS region

# Get the volume ID for the instance
VOLUME_ID=$(aws ec2 describe-volumes --filters "Name=tag:Name,Values=$INSTANCE_NAME" \
    "Name=status,Values=available" "Name=volume-type,Values=sc1" \
    --query "Volumes[0].VolumeId" --output text --region $REGION)

if [ -z "$VOLUME_ID" ] || [ "$VOLUME_ID" == "None" ]; then
    echo "Error: Unable to retrieve valid volume ID for the specified instance name."
    exit 1
fi

# Create a snapshot of the volume
SNAPSHOT_ID=$(aws ec2 create-snapshot --volume-id $VOLUME_ID --description "Snapshot for AMI" \
    --query "SnapshotId" --output text --region $REGION)

# Wait for the snapshot to be completed
aws ec2 wait snapshot-completed --snapshot-ids $SNAPSHOT_ID --region $REGION

# Register an AMI from the snapshot
AMI_ID=$(aws ec2 register-image  --block-device-mappings '[{"DeviceName":"/dev/sda1","Ebs":{"SnapshotId":"'$SNAPSHOT_ID'","VolumeType":"gp3","DeleteOnTermination":false}}]' \
    --name "AMI for $INSTANCE_NAME" --description "AMI created from cold HDD snapshot" \
    --architecture x86_64 \
    --root-device-name "/dev/sda1" --query "ImageId" --output text --region $REGION)

echo "AMI $AMI_ID registered from snapshot $SNAPSHOT_ID"

# Request a Spot instance with specified parameters
REQUEST_ID=$(aws ec2 request-spot-instances --instance-count 1 --type "one-time" \
    --launch-specification "{\"ImageId\":\"$AMI_ID\",\"InstanceType\":\"$TARGET_INSTANCE_TYPE\",\"SecurityGroupIds\":[\"$SECURITY_GROUP_ID\"]}" \
    --query "SpotInstanceRequests[0].SpotInstanceRequestId" --output text --region $REGION)

echo "Spot instance requested with ID: $REQUEST_ID"

# Wait for the Spot instance request to be fulfilled
aws ec2 wait spot-instance-request-fulfilled --spot-instance-request-ids $REQUEST_ID --region $REGION

# Get the Spot instance ID
INSTANCE_ID=$(aws ec2 describe-spot-instance-requests --spot-instance-request-ids $REQUEST_ID \
    --query "SpotInstanceRequests[0].InstanceId" --output text --region $REGION)

echo "Spot instance $INSTANCE_ID launched from AMI $AMI_ID with instance type $TARGET_INSTANCE_TYPE, gp3 volume, and security group $SECURITY_GROUP_ID"

# Tagging the launched instance with the specified name tag
aws ec2 create-tags --resources $INSTANCE_ID --tags Key=Name,Value=$INSTANCE_NAME --region $REGION

# Get GP3 volume
GP3VOLUME_ID=$(aws ec2 describe-volumes --filters "Name=volume-type,Values=gp3" --query "Volumes[0].VolumeId" --output text --region $REGION)

# Tagging the storage with the specified name tag
aws ec2 create-tags --resources $GP3VOLUME_ID --tags Key=Name,Value=$INSTANCE_NAME --region $REGION

echo "Tags added to the launched instance and storage."

echo "Deleting cold HDD, AMI, and snapshot..."
aws ec2 deregister-image --image-id $AMI_ID --region $REGION
aws ec2 delete-snapshot --snapshot-id $SNAPSHOT_ID --region $REGION
aws ec2 delete-volume --volume-id $VOLUME_ID --region $REGION 
```

WARNING: If your spot request doesn't go through, it may delete your HDD, leaving you without your data. Please keep this in mind and the script is not responsible for lost data. Make sure to take a backup of any important data to an external service before shutting off. 

Now, whenever you're ready to start your server, just launch this script on your computer. 

# Step 6: Dynamic DNS
If you're using Sunshine or NiceDCV. It is highly recommended to do this step due to [recent changes to IP address pricing on AWS](https://aws.amazon.com/blogs/aws/new-aws-public-ipv4-address-charge-public-ip-insights/) and to fix a problem with temporary IP addresses given by AWS as your IP address will change after turning off your server, causing your computer to become unpaired to the server. One way to also fix this is to use an elastic IP address but if you do decide to use an Elastic IP address, you will be charged extra when the instance is not on. This is **not** recommended as DuckDNS is a free way to fix this issue.  

To fix this, go to [Duck DNS](https://www.duckdns.org/) (which also happens to be hosted on AWS) and create an account by clicking the many sign in options at the top. Once logged in, go to domains and create a new domain like below. 

![Duck DNS new domain](https://user-images.githubusercontent.com/54446699/234106793-6204bb9b-cf07-43a6-a5e5-2e70b75ce752.png)

Create a new Lambda function and select the latest version of Python (this was tested with version 3.11) then from there, go to the "Code" tab, if not already there, and paste this code into the empty box. Don't forget to change the domain, token and region, along with supplying your instance name. Then click deploy to save the code. 

```
import http.client
import boto3
import botocore

duckdns_domain = 'yourdomain' # Just the domain part, exclude duckdns.org
duckdns_token = 'yourtoken'
instance_region = 'yourinstanceregion'
instance_name = 'yourinstancename'

def lambda_handler(event, context):
    try:
        # Connect to region
        ec2 = boto3.client('ec2',region_name=instance_region)
        res_client = boto3.resource('ec2', region_name=instance_region)
        
        # Get instance name
        response = ec2.describe_instances(Filters=[{'Name': 'tag:Name', 'Values': [instance_name]}])

        # Extract the public IP address from the response
        public_ip_address = response['Reservations'][0]['Instances'][0]['PublicIpAddress']

        # Print the public IP address
        print(f"Sending a request to DuckDNS to update public IP address of {instance_name} which currently is {public_ip_address}")

        # Update DuckDNS using URL
        duckdns_update_url = f"https://www.duckdns.org/update?domains={duckdns_domain}&token={duckdns_token}&ip={public_ip_address}"

        # Make HTTP request to update DuckDNS record
        connection = http.client.HTTPSConnection("www.duckdns.org")
        connection.request("GET", duckdns_update_url)
        response = connection.getresponse()

    except botocore.exceptions.ClientError as e:
        error_code = e.response['Error']['Code']
        print(f"AWS Error: {error_code} - {e.response['Error']['Message']}")
    except Exception as e:
        print(f"Error: {e}")
```

Then go to the "General configuration" tab and click on edit. 

![General configuration tab](https://github.com/chocolatemoo53/cloudstreaming/assets/54446699/b76e69f3-6fa9-43ba-9489-d675457b0bb4)

Then, select your role at the bottom with the "View the xxxxxxx-role-xxxx role on the IAM console". and add the **AmazonEC2FullAccess** permission with "Add permissions" button at the top right. This will allow the function to manage your EC2 instance.

Now, go to EventBridge by searching for it in the console and select your region. Create a new rule on the right hand side, with any name and description, and click next. It will ask you for a event pattern, select EC2 as the service, event type as "EC2 State-change Notifaction" then specific state(s) as running and/or pending. Under targets, go to select target type and select Lambda. Choose your DuckDNS function. 

![Connection to Moonlight example](https://user-images.githubusercontent.com/54446699/234108605-c5fdd2fc-b858-4e64-aad7-e11c6130c9bc.png)

# Pricing Overview
This overview is assuming some costs are overruled by the AWS free tier (beyond just the 12 months). The first cost is the instance. If you used it for ten hours, you would be charged about $2.50 for a G4DN.xlarge instance (us-west-2). For your storage, if it was kept the entire month, you would only play 0.015 * your storage amount. For example, 128 gigabytes totals to 0.015 * 128 which equals 1.92. This is cheaper compared to snapshot pricing kept for the entire month at $6.40. The more you store, the better the savings as well. For example, snapshot pricing for 512 gigabytes is $25.60 vs $7.68 for storing a cold HDD. 

Bandwidth pricing is also pretty expensive. More than likely, you won't meet [free bandwidth limit](https://aws.amazon.com/about-aws/whats-new/2021/11/aws-price-reduction-data-transfers-internet/) of data going OUT (EC2 connecting to Sunshine for example) but they will charge you if you go over. Sometimes, your bill may have a few costs from data transferring between regions among other small costs from bandwidth. However, for data going INTO AWS, (downloading games or lots of files onto your machine) the data is free. You can download or do whatever you need in as small or large of a quantity as you need. Also, if you didn't know, your internet connection with AWS is usually very fast. At minimum in most cases, you're getting 1 GBPS with very low ping and symmetrical speeds. 

## Comparison of pricing and power to other services
The most direct comparison you can make with AWS is alternative cloud providers like Shadow and Paperspace. The cheapest plan, with a usable GPU, ([Boost, as seen here](https://shadow.tech/shadowpc/offers)), on Shadow costs $30/month, if you choose the gaming plans. According to Shadow, it has a GTX 1080 (usually just an equivalent like P5000), eight vCores, 12 gigabytes of RAM, a 512 gig SSD by default with option for an HDD for more money plus a normal Windows 10 install with key and a 1 gig network connection.

The equivalent to this for AWS is the G4dn.2xlarge, in us-west-2, the cost is $0.4436/hour. This is a mix between cheap and powerful for spot instances, while being similar to Shadow. The RAM on this instance is 32 gigs, about double from Shadow. The GPU is somewhat more powerful compared to the 1080. The CPU has the same core count. The networking is pretty similar in speeds. Even if you do have the option to use a HDD on your AWS instance, there would be no need to. The biggest difference is storage. 512 gigs is included, much better compared to the original amount which used to be on offer. However, even on AWS, the same 512 gigs is still a pretty cheap option. Shadow does make it pretty easy to upgrade your storage and the rate is cheap but it seems the increase in storage is from a HDD, it's not increasing your SSD storage. Feel free to edit the wiki if this is wrong. 

Overall, the saving grace of a service like Shadow is just the infinite time you can use it and normal Windows 10 Home installs. This is important because some people may use their cloud computers for a long time and some may want the Microsoft Store, but AWS is still more powerful. Thus, making AWS a good alternative. 

Paperspace, the next option, is pretty similar to AWS itself. The biggest factor here though is the cost. To elaborate, you can get 2 TBs of storage, but expect to [pay $120/month](https://docs.paperspace.com/core/storage/block-storage#block-storage-pricing) while on AWS, the same amount of storage is $30/month. If you want a RTX4000, (a really great and cost effective GPU option on Paperspace), it's about .56 cents/hour which does not include IP addresses. Paperspace may offer free networking but at the cost of also paying for a static IP address as long as the instance exists, even while it's off. You'd have to find some way to use the instance with DuckDNS as well. It is still a good option however, you can get a lot of power from Paperspace, plus they offer a student discount but it's still expensive when compared using this guide/AWS infrastructure. 

When it comes to cloud gaming, at least in most of the United States, you have the option to play with cloud gaming services like GeForce Now, Xbox Cloud Gaming and Amazon Luna. For Xbox, you'd have to pay for Game Pass Ulitmate at the time of this writing, which is $16.99/month. For GeForce Now, the cheapest plan is $9.99. The problem with both services, however, is the limited game library and limitations to their respective platforms. Some games on GeForce Now only work with Steam and/or Epic copies. If you own a GOG copy of a game, and it's not available on GeForce Now, you're out of luck. Another limitation is the lack of indie games, the way some game mods work, custom textures, and even multiplayer with PC, in the case with Xbox, all usually require a Windows PC. If you want to play these games or do any of these modifications to your games, the best possible way is to own a computer. Obviously, if you're sinking hundreds of hours on a game a week, somehow, cloud gaming may not be right for you. Without the infinite amount of time available to you with some cloud gaming providers or owning a PC, you might be better off choosing to not use AWS. Although it does seem they would be using AWS for Amazon Luna, it is not an easy way to do something similar to this guide, and the game library is once again, limited in what it can play. Amazon Luna costs $9.99/month and feels great to use but it's not a free for all service. You might not feel like it is after reading it out loud but these services do offer good value and are recommended for most people. It's a lot less work compared to this. 

# Optional: Potentially faster storage
These instances come with a NVMe drive built-in. The catch is, it erases your data after turning it off. To solve this, you can sync your EBS volume and the NVMe drive together using software like rclone to backup the NVMe to the EBS. These drives are decently faster, especially on the larger instance sizes, than the default GP3 volume and have lower latency but you can also modify GP3 volumes to be faster. Doing this step can be complex for some and is completely optional, you should just use your EBS volume. Especially since the NVMe limits your storage to whatever amount the instance comes with. 

# Enjoy your instance!
Finally, the end result is a very cost effective workstation instance on AWS, which runs a very powerful workstation GPU ready for lots of things. We've accomplished this first when we requested the best priced instances by using spot instances. Then we used this script to quickly setup the basics needed for our instance to run and view a low latency picture from our machine. Afterward, we installed the best video drivers for our use case. We moved onto making our storage cheaper and making it easier to start and setup an instance every time we want to use it. Then we finally made it easier to access our instance when we have a dynamic IP addresses, which was done to save more money. 