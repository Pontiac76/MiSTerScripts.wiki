# About
This script re-logs onto your CIFS mount.
This script does not handle authentication to your CIFS.

I run this out of the /root directory when needed.

# Requirements
This script relies on the script from the MiSTer-devel scripts.

https://github.com/MiSTer-devel/CIFS_MiSTer

# Recommendations
It is HIGHLY recommended to run on your Local Area Network via a hard-wired setup, and not over WiFi, and not over the Internet via a VPN.

That isn't to say you can't use WiFi or the Internet, but they're not as stable connections as a wire.

# License
This is Public Domain, MIT, whatever.  I'll never take someone to court when the documentation is longer than the BASH script. ;)  If you use it, let me know, I'd like to hear about it, but it's ABSOLUTELY not a requirement!

I do not have any direct Rights to the name MiSTer.

# Pros/Cons to using NAS/Remote Storage
## Pros
* Your remote storage, Windows, Linux, or proprietary NAS, is probably going to be bigger and faster than your SD card or USB stick. _(You can keep full sized disk images (Floppy/Hard Drive) and ISOs on your NAS and access them that way rather than eat up space on your SD card)_
* If you're running on a GigE network, you'll be reading files faster than your SD card or USB stick.
* You can manage the files without having the MiSTer on since the shares are on your NAS and not on the MiSTer
* There's no physical attention your MiSTer is going to need (No removing USB sticks)
* Updates act in real time as it gets as far as your MiSTer is concerned (You may need to just leave then go back into the _Network directory)
* SD cards fail more frequently than a proper NAS

## Cons
* You're bound to running this on your LAN.
* You need to have a working network connection to your server

# Setup
## Network share
### NAS Setup
This is going to vary wildly between systems.  You're basically creating a Windows Share, or a Linux Mount with either NFS (Network File Storage) or Samba mount or whatever flavour of naming convention there is out there.  Essentially you're telling your OS that you want to share a directory out to the rest of the network.

How that's done exactly, that's not in the scope of this document.

### MiSTer CIFS Mounts
Edit the /media/fat/Scripts/cifs_mount.sh script and configure the essentials;

* **SERVER** is the IP or hostname or FQDN/Fully Qualified Domain Name (If you have DNS setup correctly) for the server you're connecting to
* **SHARE** is the mount point on the server.  So \\YourHost is what SERVER is, while SHARE would be \\YourHost\SHARE
* **SHARE_DIRECTORY** is the directory structure within SHARE.  I have this defined as games/Network as an example and proceed to use below.
* **USERNAME** and **PASSWORD** are set as you defined them when creating the share on the server.
* **DOMAIN** I set to ".".  My NAS requires this for some reason.

With the assumption that your NFS mount has a path \\YourServer\MiSTER as the root UNC path, create directories literally named "games" and then in there, "Network".

You will effectively have something like:

\\YourServer\MiSTer\games\Network

Within this Network directory, create directories (Case sensitive) that match the directories in the /media/fat/games directory on your MiSTer.

# Script activities
The script will
- Delete all _Network SymLinks found in /media/fat/games/  (SPECIFICALLY {Underscore}Network) 
- - This does not remove any actual content, just a pointer to the network share.
- - All your content will live on the network share, not on the MiSTer
- With the list of the directories in games\Network the script will create the matching _Network symlink in the fat/games/{FoundDir} directory.
- - So if you have a path \\YourServer\MiSTer\games\Network\AO486 the script will create a Symlink to that path named /media/fat/games/AO486/_Network

# MiSTer CIFS mount/unmount
The CIFS scripts provided by the MiSTer development team mounts the network shares to /media/nas

# In the cores
When you launch a core and go to mount an image, and if the share exists for that share, you'll see a _Network path you can go into.  This now points to your NAS.

***

# Why not use.....
## SD Cards

They fail, they're slow, and I don't trust them.  They're not designed to be used for something that holds any kind of operating system that can do heavy writing.  They do have a lifespan, and yes that span DOES vary.  Quality is of absolute importance, but when you can pick up a small SD card on the cheap, then put the relevant information somewhere else and still have it accessible in most situations, why would you keep important data on something that can fail?

SD cards are "ok" for devices that are mostly read only operating systems.  If you're moving files around, writing data, updating the cores, etc, etc, wear is going to happen in the circuitry itself.

## USB Sticks
Although convinient, I prefer to not have to unplug and plug in sticks frequently.  MOST MiSTer users I admit keep their DE10s wide open with specific cases built to allow for easy access to the USB ports just to keep the small aesthetic.  I get it, and I understand that.  I, however, do not like the look of having wires and sticks spider out from the case, so I 3D Printed my own wide fat case that hides the cables, which then makes it more difficult to deal with USB sticks.

Not to mention, wear and tear can occur on both the MiSTer and the stick itself.  I'm ALL about longevity and if I can have a solution where the wear and tear hits ZERO, I'm aiming for that.

## SSD Drives
Depending on the speed of a USB stick, you're going to run into saturating the USB bus itself.  SSD drives are seriously faster than USB sticks.  But, because of USB2 speed limitations, you're not getting the same price to performance ratio as you'd get with a half decent USB stick of matching size.  If the fastest USB stick is slower than the slowest of any SSD drive, and if that fastest USB stick is still not performing at its fastest bit rate, then SSDs aren't going to be as performant as they can be.

Depending on the SSD drive, you'll also be looking at current (power) limitations that could brown out or cause data problems.
