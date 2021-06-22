First, run this script as the built-in Administrator because Open-stream crashes upon any UAC prompt! The built-in Administrator _should_ have no UAC prompts, and so, no crashes. Along with that, the automatic log in only works (at least for now) with the Administrator user. Thinking about doing it on a non-Administrator (that's built-in)? The script will not start. 

Second, if you just want the registry fixes, you can just download step 2 individually, and voilà! 

## Disclaimer: 
This script is **not** affiliated with Open-stream, or its developers. Please **do not** contact them directly for support on using this script. If you're having problems with Open-stream, **do not** report it on GitHub. Instead, you'll want to report it to them directly on [Discord](https://moonlight-stream.org/discord). You must mention you're using the BETA application, and use the proper channel (#open-stream)

![Open-stream Discord channel](https://i.ibb.co/Ptd3Tcm/image.png)

# How to start the script
With this modified version of Parsec's tool command, you can start this script directly in PowerShell:

```
[Net.ServicePointManager]::SecurityProtocol = "tls12, tls11, tls" 
$DownloadScript = "https://github.com/rionthedeveloper/cloudopenstream/archive/refs/heads/main.zip"  
$ArchivePath = "$ENV:UserProfile\Downloads\cloudopenstream"  
(New-Object System.Net.WebClient).DownloadFile($DownloadScript, "$ArchivePath.zip")  
Expand-Archive "$ArchivePath.zip" -DestinationPath $ArchivePath -Force
```

Then go to downloads, open the cloudopenstream folder and right-click `starthere.ps1`, and run with PowerShell.

# What to do if something crashed
Check the log.txt file inside the folder, this may reveal needed information like the exit code and if any problems with the code occurred. If there is a problem with the code, and it's not because of a user error like a misconfigured installer, [report it as an issue](https://github.com/rionthedeveloper/cloudopenstream/issues) on GitHub. Make sure to remove any sensitive information before uploading the log file.

## Overview of step one
Step one is not very complicated, it uses some basic code to download then install a file from the internet. Sometimes, you need to interact with the installers. Failure to install properly will cause a crash, so be careful while using the script.

**When installing the GPU drivers, please restart when the Parsec script prompts you!** It is not a bad thing if you don't, it's just unadvisable. 

After this step is completed, the desktop will have a "continue" button, don't worry. This is just in case the script doesn't automatically start when you log back in. If you don't need it, feel free to chuck it in the recycle bin.

I tried to automatically install as little software as possible, so there's nothing that you wouldn't _really_ need. 

You can also install Sunshine as an alternative to Open-stream, in case if you prefer that. 

## Overview of step two
Step two is a little more complicated, it installs missing Windows features, prompts you over various things, and in general does various changes that would otherwise take time to do. 

I tried to make everything totally harmless, so that they were erasable if you didn't like it. 

Explanation of the prompts: 
The first prompt is your password, this is stored as a secured value to PowerShell and only converted into anything readable by the computer once. The second prompt is your timezone, this needs to be an exact name of your timezone, like "Pacific Standard Time". This means, no short-name like PST or EST. The final prompt is about the wallpaper, which is not supported by every cloud computer. This changes the wallpaper to the default Windows 10 wallpaper.

Why did I add a wallpaper question? It's because it's just a small addition, which is why it's entirely optional. The same goes for the timezone, it's not needed, and it just another small addition. 

## Overview of step three
This part is entirely optional, and just installs some basic software like Steam for an even quicker setup.