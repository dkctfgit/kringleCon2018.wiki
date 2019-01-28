Hint Provided: 
   1. "Have you heard that Kringle Castle was hit by a new ransomware called Wannacookie? Several elves reported receiving a cookie recipe Word doc. When opened, a PowerShell screen flashed by and their files were encrypted. Many elves were affected, so Alabaster went to go see if he could help out. I hope Alabaster watched the PowerShell Malware talk at KringleCon before he tried analyzing Wannacookie on his computer. An elf I follow online said he analyzed Wannacookie and that it communicates over DNS. He also said that Wannacookie transfers files over DNS and that it looks like it grabs a public key this way. Another recent ransomware made it possible to retrieve crypto keys from memory. Hopefully the same is true for Wannacookie! Of course, this all depends how the key was encrypted and managed in memory. Proper public key encryption requires a private key to decrypt. Perhaps there is a flaw in the wannacookie author's DNS server that we can manipulate to retrieve what we need. If so, we can retrieve our keys from memory, decrypt the key, and then decrypt our ransomed files."
   2. "Word docm macros can be extracted using olevba. Perhaps we can use this to grab the ransomware source."
   3. https://www.youtube.com/watch?v=wd12XRq2DNk

The Malicious file can be downloaded from (DO NOT DOWNLOAD THIS TO YOUR WORKING PC ONLY ON VM): https://www.holidayhackchallenge.com/2018/challenges/CHOCOLATE_CHIP_COOKIE_RECIPE.zip

Objective Description can be found in the image below

![obj92](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/obj92.PNG)

First step is first, in your VM, unzip the file and put it to a folder that you wish to access it from. The password to unzip the file is **"elves"**

Then install olevba for this objective. You can find how to download and install olevba here: https://github.com/decalage2/oletools/wiki/Install

After downloading/installing olevba, run olevba. This can be done on Command 

**olevba CHOCOLATE_CHIP_COOKIE_RECIPE.docm**

This will show this

![obj921](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/obj921.PNG)

We can see there is some kind of base64 encrypted lines there under AutoOpen() function as it says "FromBase64".

We can take this to CyberChef and decrypt it. 

When we decrypt the base64 encrypted lines on CyberChef, it shows a binary data instead.

![obj92cyberchef](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/obj92cyberchef.PNG) 

Then when we look at the code again, we can see it has been Compressed. We can add more decryption method to our CyberChef. Type **Deflate** to operations search on CyberChef and try all of them until you find one that gives you readable characters.

After trial and error, we can see that using Raw Inflate on top of Base64 Decryption got us readable character. In the output we can see a domain **"erohetfanu.com"** 

![obj92solved](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/obj92solved.PNG)

 

