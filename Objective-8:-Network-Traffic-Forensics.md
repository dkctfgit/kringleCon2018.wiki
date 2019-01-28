Hint Provided: 
   1. https://www.youtube.com/watch?v=PC6-mn9g9Cs 
   2. https://www.youtube.com/watch?v=YHOnxlQ6zec

Objective Description can be found in the image below

![obj8](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/obj8.PNG)

Link to the packanalyzer: https://packalyzer.kringlecastle.com

Step 1 is to go to the packanalyzer and create an account. Do note that the log-in details gets washed out every few hours so the log-in account will dissapear every few hours.

Also note that firefox seems to be very slow with this website. Try using Google chrome for this task.

After logging in, you will be able to see a button to upload a pcap file, sniff traffic and it shows captured files. Since the main screend is pretty hard to analyse stuffs, it will be easier to download the pcap file from the "Captures" button and download pcap file then open it with the wireshark.

![obj8p1](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/obj8p1.PNG)

Once you open it with the Wireshark, you will realise that traffics are encrypted. 

![wireshark](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/wireshark.PNG)

when you talk to the Sugarplum Mary, she tells you that 

   1. Development code is still sitting in the web root, where HTML comments are left behind and can grab source-side code. 
   2. Suspicious development code that's using environment variable to store SSL keys to open up directories.
   3. Manipulating values in URL gives back weird and descriptive errors.

Sounds like we can retrive SSL key to decrypt our traffic! 

So by pressing ctrl+u on the packanalyzer site (make sure you are logged in), you can see the source code.

Once you start scrolling down, you will see "File upload Function. All extensions and sizes are validated server-side in app.js". So we should find the app.js file. 

In the code it seems that there are files located in the pub folder. So we try try the link

**view-source:https://packalyzer.kringlecastle.com/pub/app.js**

Once you do that, it will open up the app.js file.
Once you start reading the app.js codes, you will see this **dev_mode = TRUE**. For router.get(which is Node.js's way of interpreting URLs), we note that it gets it's directory structure from env_dirs, which is gained from load_envs.

Load_env gets directory name from object.keys(process.env). So you end up with an array of variable names.

Since we know that dev_mode is true, there must be a dev folder somewhere and code shows that there would be a folder based upon the process.env.DEV varaible. This tels us that /dev/ is a valid directory as it tells us an error "Error: EISDIR: illegal operation on a directory, read"

That must mean that process.env.SSLKEYLOGFILEalso has a folder name of sslkeylogfile. 

Once we try using /sslkeylogfile/ directory, it will tell us that the access is restricted with an error 
Error: ENOENT: no such file or directory, open '/opt/http2packalyzer_clientrandom_ssl.log/' which looks like whatever environment name we put in the url, it gives the content echoed back to us.  

Since in our app.js code, it had "__dirname + process.env.DEV + process.env.SSLKEYLOGFILE )", we can try **view-source:https://packalyzer.kringlecastle.com/dev/packalyzer_clientrandom_ssl.log** and IT WORKS! 

![sslkeylog](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/sslkeylog.PNG)

Since we want to have SSLKEYLOG which was captured very recently, sniff the traffic again, then grab the key log file when capture is completed and save your SSLKEYLOG to text file via copying and pasting into notepad.

Once you save the SSLKEYLOG to text file, open up the new pcap file you have just sniffed on the Wireshark. Once you open pcap file on Wireshark, navigate to Edit -> Preferences -> SSL (side bar scroll) -> upload your sslkey on (Pre)-Master-Secret log file name.

![sslkeylocation](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/sslkeylocation.PNG) 

Once it's been decrypted, in the search function of the Wireshark, use **http2.data.data** as a filter. Doing so, it will only show you the output with http2. Then click on files that has info section's description as "(Application/json) -> Hypertext Transfer Protocol 2 -> Javascript Object -> Object and search for Alabaster.

![alabasteruser](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/alabasteruser.PNG)

From here, we got alabaster's username and password. Log-in to packanalzer with Alabaster's account.

Once you log in, go to capture and there will be a pcap file that's already downloadable. 

When you follow the information message description, you will be able to find which one to look at.
In this objective, we have to have a look at the one with "mail.kringle...postfix"

Go to the one, right click -> follow -> TCP stream and you will see the base64 encrypted messages. 

![base64](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/base64.PNG)

Decode the base64 from base64 decoder you can find online. I used CyberChef (https://gchq.github.io/CyberChef/)

![base64decode](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/base64decode.PNG)

Then you will realise the file is in pdf format. To read it, you have to save this into a pdf. Once you save it to pdf file (cyberchef allows you to save the output to pdf), scroll down and you will see the answer is "Mary Had a Little Lamb"

![obj8solved](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/obj8solved.PNG)
















