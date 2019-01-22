Hint Provided: https://blog.rackspace.com/passwords-on-the-command-line-visible-to-ps

Objective description can be found in the image below.
![elf4obj](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/elf4obj.PNG)

When we open this terminal we see this:
![elf4](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/elf4.PNG)

So we want to have a look at what's going around/happening with this terminal. To do so, we are using ps command.
Ps command is is used to provide information about the currently running processes. 

We are going to use "ps aux" where 

a = show processes for all users

u = display the process's user/owner

x = also show processes not attached to a terminal


By doing this, we get this
![psaux](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/psaux.PNG)

We can see that the line is cutting out. Due to this, we have to use |less after our aux. "ps aux | less" as less allows us to view one screenful instead of cutting out the line.

![psauxless](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/psauxless.PNG)

Now we can see that there is something interesting. In the output, there is a word "directreindeerflatterystable" which doesn't sound normal or usual. But we can also see -U, which is usually used as a username of some sort for samba. And also we can see the SMB path (Server Message Block (SMB) Protocol is a network file sharing protocol) as //localhost/reort-upload/.

After googling how to copy file with smbclient and path to directory, found https://askubuntu.com/questions/749070/copy-file-with-smbclient-and-path-to-directory.

Which says: smbclient -U someuser%somepassword //10.0.1.250/Home --directory Public/Offline -c 'put test.deb'

Following the answer from the forum, the smb line became:

smbclient -U report-upload%directreindeerflatterystable //localhost/report-upload -c 'put report.txt'

![elf4done](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/elf4done.PNG)

