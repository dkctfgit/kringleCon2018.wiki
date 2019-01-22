Hint Provided: https://tm4n6.com/2017/11/15/forensic-relevance-of-vim-artifacts/

Objective description can be found in the image below.

![elf3obj](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/elf3.PNG)

Opening up the terminal, you get this

![obj3terminal](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/obj3terminal.PNG)

At first, you can use "history" command to see the previous user activity. 

![elf3his](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/elf3history.PNG)

We can see that secret folder was made, vim text editor was used then it replaces string with vim.
So now, we can have a look at the .viminfo which remembers the information of internal command activities.
To read the .viminfo, you got to use "cat .viminfo"

![viminfo](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/elf3viminfo.PNG)

Here we can see the timestamp and we can see that after the poem was created in secret folder, Elinoire was replaced by NEVERMORE with timestamp. 

Now we can use ./runtoanswer and gets us hint to go to the next objective, which is objective 3.

![elf3solved](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/elf3solved.PNG)