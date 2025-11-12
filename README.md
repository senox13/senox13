# Who am I?

I'm Alex. You may also know me by the screen name senox13. I am a lifelong tech enthusiast from the California Bay Area. I've always been the kind of person who was driven to understand the innerworkings of everything around me, and I was introduced to the tech world very early on in life by my grandfather. Because of him, I regularly had access to old, decommissioned PC hardware to fiddle with and learn from (in addition to having someone to clean up my mistakes when my tinkering inevitably rendered my family's home PC inoperable).

My first exposure to code was in a class on game development at a local tutoring center, using GameMaker's built-in language GML. It was *far* from a comprehensively capable language, but it did teach me some of the basic concepts that would eventually prove useful when I decided to try learning Java as a teenager in order to understand the innerworkings of Minecraft.

Well over a decade later, I am still actively involved with the Minecraft modding community (specifically the NeoForge modloader), and my interest in software development still has a particular focus on video games, as they often contain some very clever data structures and algorithms that cannot be found anywhere else. Over the years, I've also worked extensively with Python and C#, which remain some of my favorite languages, and have done my fair share of both frontend and backend web development. My go-to 3D engine is Godot, in no small part due to its strong commitment to FOSS principals and support for C#.

# Home tech stack
I run two servers out of my home network, which spans two buildings, with each device serving its own distinct set of roles. Everything from this point down is highly technical and will not mean much to anyone unfamiliar with PC hardware.

### Server A

##### Hardware
This is a Raspberry Pi 4 model B with a 64GB class 10 SD card and a 64GB low-profile USB 3.0 storage device persistently connected for automated backups. It lives on my desk, underneath my left-hand monitor, inside of a very cute little iUniker brand case with an integrated fan and adhesive heatsinks. It has a hardline connection to a switch at my desk, which in turn is connected to an ethernet outlet I installed into the wall of my house, which leads to an underground ethernet cable that I ran to my router in a separate building. This device has no backup power supply, as it is not used for anything vital enough to justify it.

##### Software
This device acts as a bastion host (also commonly called a jump server) for access to my internal network. It also acts as a host for my own countless private Git repos, as it is the only device on my network directly accessible via SSH. **The repos publicly available on this GitHub account are exclusively the ones that I feel are of sufficient quality to make public.** I also use this device for some limited CLI-based development work, via `tmux`, `vim`, and occasionally `ranger`. This has the convenience of allowing me to access a pre-setup dev environment from any device, including my phone.

### Server B

##### Hardware
This is my actual heavy compute hardware. It lives directly underneath my router, with a hardline network connection. It, along with my router and modem, is connected to a small battery backup, which gives me a few minutes to gracefully shut everything down in the event of a power outage. Its specs are as follows:
```
Motherboard:      MSI X99A SLI PLUS
Processor:        1x Intel Xeon E5-2620 v4
Memory:           4x Micron 16GB 2Rx8 2400MT/s DDR4 ECC DIMMs
Power supply:     Corsair RM750x
Drive controller: Adaptec RAID 5405Z (this just acts as a drive controller since I run software RAID)
Graphics:         Nvidia GTX 1060 3GB (this is wildly excessive of course, but my cheap little 1GB
                  card died and this was what I had on hand)
Storage:          1x 128GB NVMe SSD, acting as the OS drive
                  2x 3TB HDDs in a RAID 1, for automated backups
                  Vantec MRK-M2508T 8x2.5" drive bay
                    - 4x 1TB 2.5" HDDs in a RAID 10
Chassis:          Cooler Master HAF XB EVO (I absolutely cannot recommend this case enough. It's a test
                  bench case with handles and detachable panels on every side except the bottom, which
                  makes it a delight to work on)
```

###### Software
This is my primary hosting device for any and all of my hosting needs (except for the aforementioned Git repos). It also serves as a home for some of my longer-term backups from other systems from over the years. It has been used to host web utilities, dedicated servers for games, and Jupyter Notebooks, just to name a few examples.