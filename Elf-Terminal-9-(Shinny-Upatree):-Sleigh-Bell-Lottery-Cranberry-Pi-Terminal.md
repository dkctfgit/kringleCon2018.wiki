Hint Provided
https://pen-testing.sans.org/blog/2018/12/11/using-gdb-to-call-random-functions

When you open the terminal, it shows

![elf9](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/elf9.PNG)

Step 1 is usual, using **ls -la** to see  what is in the current directory.
Then we see a file called sleighbell-lotto which if you run it, it randomly draws a ticket for you and tells you if you got the winning number or not.

Using nm command, we can lists symbols from object files.

![elf9p1](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/elf9p1.PNG)

Once you see the nm output, if you scroll down, you can see winnerwinner, which is probably what runs when you win the winning number.

We can run gdb debugger to examine its operation **gdb -q ./sleighbell-lotto**

Since we know winnerwinner function is probably what provides/judges the winnerwinner, we want to force and execute winnerwinner function.

We can start with using **start** command in gdb, which interupts the execution in the beginning. Then we can use **jump** function. **Jump** function allows us to jump to a specific function and execute.

So we want to use **jump winnerwinner** and there we have it!

![elf9solved](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/elf9solved.PNG)









