Hint Provided: 
  1. https://github.com/dxa4481/truffleHog
  2. https://www.youtube.com/watch?v=myKrWVaq3Cw

Link provided by Kringlecon: https://git.kringlecastle.com/Upatree/santas_castle_automation

Objective description can be found in the image below.
![elf4obj](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/elf4obj.PNG)

In order to solve this, you have to install Linux and install trufflehog.

Trufflehog Searches through git repositories for secrets, digging deep into commit history and branches. This is effective at finding secrets accidentally committed.

If you don't want to download VM, feel free to install Ubuntu bash on windows. 
All information on how to install trufflehog can be found in the hint 1 link above.

This objective is a piece of cake with trufflehog as you only need 1 line of command to complete this.

**"trufflehog https://git.kringlecastle.com/Upatree/santas_castle_automation"**

![obj4output](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/obj4output2.PNG)

From here we can see the password is: Yippee-ki-yay

