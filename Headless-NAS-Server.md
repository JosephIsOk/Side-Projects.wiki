## Specs/Programs I'll be using

CPU: Intel i3 10105f (comes with a CPU Cooler)
Motherboard: Gigabyte B560M DS3H AC
Memory: Power X Gaming Turbine 8GBx2 DDR4 3200
Storage: Teamgroup m.2 NVMe SSD 512GB
Case: Eclipse P360A


## Details

The goal for this project is to create a NAS Server. Initially I thought because I don't have a GPU installed nor does my CPU have integrated that it would be quite challenging to set up one. However I learnt that the way in which systems boot up is typically they look for the contents within each drive and see which one has an OS in it. Once found, it'll then boot up the OS. Also if you have access to a PC that can provide graphics, you can do most of the set up there to see whether or not it works. If you know it works, you can then sign in to your router and obtain the Servers IP Address through there.

## Setting TrueNAS onto a Bootable Drive.

In order to do this, you'll want to get the ISO file for TrueNAS (can be found on their website) as well as a software that can help bootup TrueNAS (I went with balenaEtcher).



## Setting Up a Static IP Address via TrueNAS

On the TrueNAS GUI website, open up shell. Once loaded type in the following command: `/etc/netcli`. This will open up the configuration menu for your NAS server.

Go to Network -> Interfaces to check whether or not DHCP is enabled. If DHCP is enabled click the right arrow and select _Edit_. Uncheck the _DHCP_ box. At the IP Addresses section, select an IP Address that falls in the range of your router (you can find out the range of available hosts by finding out either the subnet mask or CIDR. Once done click apply. To test if the IP address matches the one you currently have set, you can click the _Test Changes_ located at around the top of the screen (below _Interfaces_). Once done, click save changes.

## Reserving a Static IP Address via Router

I figured that in order to avoid other devices obtaining a static IP address dedicated to the TrueNAS server, I'd have to Reserve it via router network configuration.
Because every router model has a different interface, some of the things being said may not be exact to your router. The router I'm working on is a **LINKSYS WRT3200ACM** model.

NOTE: For this one I had to contact LinkSYS support to see whether it was possible to reserve a STATIC IP address and not a DHCP IP address given how with DHCP, your IP address can change whereas with STATIC it always uses the same IP address. It seems however that while this may be the case for devices, when reserving an address via router, either or is fine.

To do this, I first signed in to the router (typed in the IP address for the router in the web url to get to the login page).
Once there, I went to the Network Map, clicked on the NAS Server -> Edit DHCP Reservation. From there, I found the IP address that I wanted to reserve. I checked the box next to it and clicked **Add DHCP Reservation**. Once done I hit **Ok**. It gave me a warning that the device with that address might have some connectivity issues but after a bit, it was all set.

Helpful tip: In case if the IP address that you want to reserve doesn't appear, you can actually add it manually by clicking the **Manually add device reservation** button located below _Reserved Addresses_.

## Setting Up a Default Gateway For NAS Server

If you intend to install plugins, some may prompt you an error 128 (could not resolve host/connect to server). One way you can fix this is by adding a Static Route to your TrueNAS server. In order to do this:

Click on Network -> Static Routes. Once there click the **ADD** button. You'll be prompted to enter a _Destination Address_ and _Gateway Address_ (there's also a description box but that doesn't need to be filled out. Set the _Destination_ address to the one you're using for the TrueNAS server and the _Gateway_ address to your router IP address. Once done click the _Submit_ button.

## Setting Up Global Configuration

If you set up a Default Gateway and still seem to be having the same issue, another fix could be that you don't have a DNS Server set up. To do this head on over to Network -> Global Configuration. From there, enter at least 1 Name Server (I used googles aka 8.8.8.8) and a IPv4 Default Gateway (Router Address). You can find your default gateway address by typing ipconfig /all in Command Prompt. Once done hit **Save** and restart the network.

## Windows 10 can't access TrueNas Share

Windows cannot access \\ Error.

Troubleshooting Steps:

* Make sure Function Discovery Provider Host Service is Running ([Click here](https://www.youtube.com/watch?v=iyNp2BIdCng) for a video on that). It wasn't running when I first checked so I started that.

* Make sure Function Discovery Resource Publication is running on your main PC (Use the video referenced earlier). It was running for me when I first checked.

* In Samba, I went to the shares file -> Edit -> Clicked on the Advanced Options and checked the "Allow Guest Access" figuring that I may not have permission. I then went to the shell and typed in the command `service smbd restart`. This command restarts the Samba sharing server and pretty much updates the changes in permission that I have made to the Share. Still didn't work.

* After trying a variety of different solutions, it dawned to me that it might be a firewall issue where File Sharing is actually disabled/blocked. I searched up how to enable file sharing and found [THIS](https://windowsreport.com/firewall-blocking-file-sharing/) site that covered the steps. As I got to the **Manage Advanced Sharing Settings** page, despite _Network Discovery_ turned on, _File and Printer Sharing_ was turned off. I toggled it to on and restarted my PC to apply the changes that have been made.

* Someone had a similar issue to me and their fix was that they apparently had DNS Client Service Disabled. To check, I 

- Opened the Run dialog box (Windows key + R)

- Typed in the command `services.msc`

- Scrolled down to _DNS Client and Services_

Unfortunately it was enabled for me so that wasn't causing the issue.

I came across this site that listed me a bunch of solutions that could potentially solve my issue. Here it is: [Can't Access Shared Folders from File Explorer in Windows 10](https://docs.microsoft.com/en-us/troubleshoot/windows-client/networking/cannot-access-shared-folder-file-explorer)

One of the solutions I tried was to Turn on the SMB 1.0 support feature from Control Panel. To do this I

- Opened Control Panel

- Select Programs > Programs and Features > Turn Windows features on or off > SMB 1.0/CIFS File Sharing Support

- Checked the box next to SMB 1.0/CIFS Client, and then press Enter

Once done, I restarted my PC.

Seemed like we were finally getting somewhere cause once I typed in \\[server ip address] it didn't prompt me an error. Instead I was welcomed with this: 
![image](https://user-images.githubusercontent.com/70912131/181840453-61f72caa-a1f4-45d9-ad6b-ff64aabfcb6a.png)

When I clicked on the "homes" folder, I got the same error however. Now if I typed in the shares folder along with the \\ip address I probably would've been able to access it but me being me, I wanted to see if I could just click the folder for convenience sake. (FUTURE NOTE: Even when I typed in the correct directory I still wasn't able to access it. This was fine however cause I figured that it might actually have something to do with TrueNAS (in particular storage permissions)). 

Once I had a lead on where the issue might be occuring, I did a bit of research online and came across [THIS](https://www.youtube.com/watch?v=R-5jbDTCsOE&t=523s) video.

I couldn't believe that I haven't thought about this earlier but I had to assign permissions to the storage via assigning a group I had created earlier to it and give access for it to R+W. This took a bit of time but compared to all of the other troubleshooting steps that I did prior to this, it seemed like it was nothing.
I'll break down the process into 3 separate sections.

### Creating a New Dataset

On the TrueNAS GUI main menu, on the left side of the screen locate Storage -> Pools -> Click on the 3 dots next to the storage pool that you wish to use -> Add dataset. Once there, give it a name, leave everything else as it is and hit submit (default settings for the dataset is fine unless you want to make some changes to it though I'd recommend doing a bit of research before messing around with it). Once done, in the storage pool, navigate to the dataset you just created and hit the 3 dots -> edit permissions. By default it should be set to linux default settings. In order to add a group/user to it, you're gonna want to click the button labelled _USE ACL MANAGER_. Select a Preset ACL (note: for security purposes, it'd be ideal to select **RESTRICTED** however because I wasn't focusing on security but rather simply getting this to work I selected **OPEN**. Once you've selected the preset go on over to _User_ and use the one you've made previously (if you can't remember what the user name was head on over to Accounts -> Users). Do the same thing for group (again, if you can't remember, Accounts -> Groups). Be sure to check the _Apply User_ box and the _Apply Group_ box. This is mainly if you already have other Users/Groups that already have been added to the ACL Preset. 

If you've set the present to _OPEN_ you don't need to worry about this, however if it's set to _RESTRICTED_ follow this step. In the _group@_ under _Permissions_, set it to Full Control. That way the users in said groups can have full control over the storage and what they want to do. Hit save.

### Create Windows SMB Share

Navigate to Sharing -> Windows Shares (SMB). Go to MNT -> Pool (Storage that you're using) and select the ACL permissions that you just set up. Give it a name, you can leave the defaults as is and hit **Submit**. To test it out you can open up (on anything but your NAS server) file explorer and type in the directory path `\\[ip address to the NAS server]`. Once done hit enter and you should be prompted a username and password. Enter the credentials and then BAM! You can now remotely transfer data onto the NAS storage.


