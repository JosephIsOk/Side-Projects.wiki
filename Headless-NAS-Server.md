


## Windows 10 can't access TrueNas Share

Windows cannot access \\ Error.

Troubleshooting Steps:

* Make sure Function Discovery Provider Host Service is Running ([Click here](https://www.youtube.com/watch?v=iyNp2BIdCng) for a video on that). It wasn't running when I first checked so I started that.

* Make sure Function Discovery Resource Publication is running on your main PC (Use the video referenced earlier). It was running for me when I first checked.

* In Samba, I went to the shares file -> Edit -> Clicked on the Advanced Options and checked the "Allow Guest Access" figuring that I may not have permission. I then went to the shell and typed in the command `service smbd restart`. This command restarts the Samba sharing server and pretty much updates the changes in permission that I have made to the Share. Still didn't work.

* After trying a variety of different solutions, it dawned to me that it might be a firewall issue where File Sharing is actually disabled/blocked. I searched up how to enable file sharing and found [THIS](https://windowsreport.com/firewall-blocking-file-sharing/) site that covered the steps. As I got to the **Manage Advanced Sharing Settings** page, despite _Network Discovery_ turned on, _File and Printer Sharing_ was turned off. I toggled it to on and restarted my PC to apply the changes that have been made.