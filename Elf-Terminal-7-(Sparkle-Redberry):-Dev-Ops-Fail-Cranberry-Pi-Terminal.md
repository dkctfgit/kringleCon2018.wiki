Hint Provided:
   1. https://en.internetwache.org/dont-publicly-expose-git-or-how-we-downloaded-your-websites-sourcecode-an-analysis-of-    alexas-1m-28-07-2015/
   2. https://gist.github.com/hofmannsven/6814451

When you open the terminal, it shows

![elf7obj](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/elf7.PNG)

step 1 is to list all files. Once you list files, you will see the clone of the repo (kccomfmgmt)

![elf7p1](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/elf7p1.PNG)

Once you go into the git repo, since the Sparkle Redberry wants to see what happend previously, we can use **"git log"** to see previous commits. Which shows image below.

![elf7p2](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/elf7p2.PNG)

In here, we can see on the November 8th, "Per @tcoalbox admonishment, removed username/password from config.js, default settings in config.js.def need to be updated before use" happened. So we want to check the version before this. So we will be using "b2376f4a93ca1889ba7d947c2d14be9a5d138802" commit.

using the **"git cat-file -t b2376f4a93ca1889ba7d947c2d14be9a5d138802"** we can see that this was a commit.
Then we can use **"git cat-file -t b2376f4a93ca1889ba7d947c2d14be9a5d138802"** to see the detail. This will show hash of tree and etc we can navigate around.

Using the **"git cat-file -t**" navigate to tree -> server -> config -> config.js 
Then we have it there! The password is: **twinkletwinkletwinkle**

NOTE: We found config.js file as the commit talked about config.js has to be updated before use. 

![elf7solved](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/elf7solved.PNG)
