Hints Provided:
  1. https://github.com/BloodHoundAD/BloodHound
  2. https://youtu.be/gOpsLiJFI1o

Objective Description can be found in the image below
![obj5](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/obj5.PNG)

The link in the objective to downlaod the VM ova file is: https://download.holidayhackchallenge.com/HHC2018-DomainHack_2018-12-19.ova

Before starting this challenge, make sure to have your VM set up. 
VM I used is: https://www.virtualbox.org/wiki/Downloads

1) Download the .ovf file from the website provided by KringleCon.
2) For people who haven't used .ovf file before, it is simpler than installing via using .iso file. Simply go to top left, File -> Import Appliance -> select your .ovf file and it will set it up for you. 
3) After it is set up, it will take you to the starting page. Click "setting" which is located next to the "new" botton and make sure to change settings to your approperiate setting. I used:
   * **Linux Debian 64bit (This is very important. If you don't change this to 64bit, and use 32bit, it will not run     the VM and it will leave you with blackscreen)**
   * 4096MB base memory
   * 128MB Video memory 
   * Enable 3D Acceleartion & Enable 2D Acceleration
 
Once that's all set up and you run the vm provided by KringleCon, it will display this
![vmrunning](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/vmrunning.PNG)

Bloodhound is already set up in this VM. Run Bloodhound. 

![bloodhound](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/bloodhound.PNG)

The objective asked: "find a reliable path from a Kerberoastable user to the Domain Admins group. What's the user's logon name?" 

So click the 3 line tab -> queries -> Shortest Paths to Domain Admins from Kerberoastable Users

![bloodhoundstep2](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/bloodhoundstep2.PNG)

Once you get into the shortest path, you will see number of paths.
In our objective message, it stated that "Remember to avoid RDP as a control path as it depends on separate local privilege escalation flaws." so we can avoid all RDP and there is only one path left. The one path that's left is circled in blue in the image below. That's the answer! 

Answer: LDUBEJ00320@AD.KRINGLECASTLE.COM

![bloodhoundstep3](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/bloodhoundstep3.PNG)



