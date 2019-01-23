Hint Provided: 
  1. https://portswigger.net/kb/issues/00600100_directory-listing
  2. On a website, finding browsable directories is sometimes as simple as removing characters from the end of a URL. - Minty       

Objective description can be found in the image below.

![elf2q](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/elf2.PNG)

This objective can be accessed from: https://cfp.kringlecastle.com/

Once you get into the website, click "Apply Now" button which will redirect you to: 
https://cfp.kringlecastle.com/cfp/cfp.html

When you go to the website both apply now website and the main website doesn't really have anything interesting. 
Even when you use Ctrl + U on Firefox to check the source code, there isn't really anything interesting, but there is few sub folders that exist. (E.g. ..layout/styles/layout.css)

This tells us that it might show us contents if we remove content/file name from the URL which is a very simple, classic example.

Remove 'cfp.html' from the URL. (https://cfp.kringlecastle.com/cfp/) and it displays this

![obj2](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/obj2.PNG)

And we see the rejected-talks.csv file. Go into the csv file, and do a quick search with "Data Loss for Rainbow Teams: A Path in the Darkness" and It reveals the answer: John McClane.

![obj2ans](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/obj2ans.PNG)
