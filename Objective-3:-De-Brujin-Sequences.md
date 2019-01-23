Hint Provided: https://hackaday.com/2018/06/18/opening-a-ford-with-a-robot-and-the-de-bruijn-sequence/

Objective description can be found in the image below.

![elf3obj](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/elf3.PNG)

The objective can be accessed from: https://doorpasscode.kringlecastle.com/?challenge=doorpasscode

![obj3door](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/obj3door.PNG)

In order to solve this, you need to understand what De-Bruijn sequence is. After having a quick read from google, you will be able to find out how De-Bruijn sequence works.

Before I write a Python code, I wondered how many samples can there be. 
You can find this out by going to a website that can generate sequence for you such as: http://www.hakank.org/comb/debruijn.cgi

From doing this, the sequence length is 256.

You can perform this via Burp Suite and perform a sniper attack on the checkpass.php which was the line 117 of the source code "xmlhttp.open("GET","checkpass.php?i=" + passcodeString + "&resourceId=" + resourceId, true);" as seen in the image above, you can see symbols can be changed to 0 - 3 and we can make sure the attack only performs attack where four digit numbers will only use number between 0 - 3. 

I tried using bruteforce instead while waiting for the burp to finish downloading, and managed to solve this via brute forcing faster than the download speed from the burp website which was taking 30 minutes.

![debrujin](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/debrujin.PNG)

![obj3solved](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/obj3%20solved.PNG)



