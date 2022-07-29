
## Setting Up a Static IP Address

On the TrueNAS GUI website, open up shell. Once loaded type in the following command: `/etc/netcli`. This will open up the configuration menu for your NAS server.

Go to Network -> Interfaces to check whether or not DHCP is enabled. If DHCP is enabled click the right arrow and select _Edit_. Uncheck the _DHCP_ box. At the IP Addresses section, select an IP Address that falls in the range of your router (you can find out the range of available hosts by finding out the subnet mask. Once done click apply. To test if the ip address matches the one you currently have set, you can click the _Test Changes_ located at around the top of the screen (below _Interfaces_). Once done, click save changes.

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

- Check SMB 1.0/CIFS Client, and then press Enter

Once done, I restarted my PC.

Seemed like we were finally getting somewhere cause once I typed in \\[server ip address] it didn't prompt me an error. Instead I was welcomed with this: 
![image](https://user-images.githubusercontent.com/70912131/181840453-61f72caa-a1f4-45d9-ad6b-ff64aabfcb6a.png)

When I clicked on the "homes" folder, I got the same error however. Now if I typed in the shares folder along with the \\ip address I probably would've been able to access it but me being me, I wanted to see if I could just click the folder for convenience sake.

I followed the next advice suggested on the site which was to change the share permission to Everyone.

FINALLY FOUND A SOLUTION WONT TYPE IT IN TONIGHT CAUSE ITS TOO LATE BUT THIS VIDEO HELPED ME OUT. TLDR I HAD TO CREATE A STORAGE PERMISSIONS THING AND ADD USER JOEY TO IT. ONCE DONE I CREATED A NEW SHARE USING THE STORAGE PERMISSIONS AND BAM THERE WE GO! https://www.youtube.com/watch?v=R-5jbDTCsOE&t=523s