## Issue

While I was configuring my NAS and trying to install a linux ISO onto a bootable flash drive, I picked one drive that for some reason refused to be formatted.

![image](https://user-images.githubusercontent.com/70912131/182694655-54f48d2f-de26-422c-b648-c4b74691f776.png)

## Troubleshooting

The first solution I attempted to do was to create a new policy in **Registry Editor** pretty much allowing me to read the content within the USB flash drive. I figured that the issue was being caused due to the lack of permissions. To do this I went to: H-KEY Local Machine -> System -> Control Set 001 -> Right clicked on **Control** and created a new key (gave it a proper name i.e. "Storage Device Perms"). Once done I right clicked the new key I created and created a Q-WORD (64bit Value (based on your system it'll either be 32bit or 64bit).

Once done I then ran Command Prompt as an Administrator and typed in the following commands:

`diskpart`

`list disk`

`select disk 3` (The Flash Drive I wanted to make changes to was "3").

`attributes disk clear readonly`

Once done with that I gave it a go again but to no avail. I wasn't able to format it.

I did a bit of researching and came across this software known as **EaseUS Partition Master Free**.
It's pretty much a All-in-one free partition manager designed for individual users. Even though it's a subscription service they had a free trial so I gave that a go by right clicking the drive I wanted to format. I clicked _Create_ and filled it out appropriately (I went with FAT32 format since I've used it before and haven't had much issues with it). Started the operation (took me about a minute) and boom. It was properly formatted and I was able to open up the flash drive. Was honestly worried for a second there cause I thought my failed attempt at installing Proxmox onto a headless NAS server caused my Flash Drive to become destroyed.

Really glad I came across [this video](https://www.youtube.com/watch?v=grBrPfjDRvY) by J.T. Bivens as the entire software itself was really straight forward and easy to use.

## Difference Between MBR and GPT

TLDR: They're two different partition styles. The MBR is an older system that can't support drives over 2TB among with other limitations (most likely due to it being outdated). GPT is a modern (and more popular) system that was introduced along with the switch from BIOS to UEFI firmware. When in doubt, go with GPT.