BSB Version 4.1.1 was automatically disabled because of a known Duplication Bug since 3. Of May 2023.  
To resolve the issue and reactivate the Plugin, you'll need to set two config options.  

## Disable the Bug
To disable the Bug and therefore preventing the use of it, you'll need to set `enable_inventory_click_open` to _**false**_.

## Reactivate the Plugin
To reactivate the Plugin, you'll need to set `disable_vulnerable_version_protection` to _**true**_.
This will disable the automatic check if your current version is vulnerable to any known bugs.

## Restart your Server
After changing your Configuration, you need to restart your Server.  
A reload via the /bsb reload command is not sufficient!

## Discord message about the Vulnerability
> Hey @everyone, I know that a dupe glitch has been going around in the last few days, but I simply do not have any time at all to allocate to this project. I have added the vulnerable version to the vulnerable version list. Even though this is probably a two line fix I cannot promise to release a patch on a certain date, it might be next week or next month.
> 
> If you want to keep using the plugin and disable the dupe, simply disable the right click on inventory feature; you might have to disable the vulnerable version check as well. Still, I cannot provide any guarantee that there are not other duplication glitches that might go undetected.
> 
> If you are a developer and you want to contribute to the plugin, you are welcome to do so, but be aware that I will not be able to review PRs quickly. If you want to make a fork of the plugin, feel free to do so as long as you comply with the project's license (AGPLv3) 

https://discord.com/channels/546014271461523456/546042327794450432/1103034517972852819