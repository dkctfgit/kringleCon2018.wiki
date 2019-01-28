Hint Provided: https://www.youtube.com/watch?v=ZVx2Sxl3B9c

When you open the terminal, it shows

![elf8](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/elf8.PNG)

For this terminal challenge, I highly recommend watching the hint video. It will guide you most of the steps on how you should start this challenge.

In the video, Mark Baggett mentions that there are several commands to break out of the restrictive shell. Usually those are filtered. This includes:

   1. Import 
   2. Eval - Execute Python code that does return a result via breaking filter words. E.g. import -> imp + ort
   3. Exec - Execute Python code that does not return a result via breaking filter words. E.g. import -> imp + ort
   4. Compile

When we run each of them, you will be able to see that all of them are filtered except **Eval** where we can break filter words.

When we try to run **a = eval('os.s' + 'ystem("id")')** 

it shows that os does not exist in this module. So we will have to import the os module. This can be done via using

**os=eval('__imp'+'ort__("os")')**

as import is an invalid syntax so we can divide them up like this and add __ next to it.

Then when you run **a = eval('os.s' + 'ystem("id")')** again, it will show the output of the id. 
Then when we replace the id with the ./i_escaped command, **a = eval('os.s' + 'ystem("./i_escaped")')** we have successfully completed the task.

![elf8solved](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/elf8solved.PNG)

