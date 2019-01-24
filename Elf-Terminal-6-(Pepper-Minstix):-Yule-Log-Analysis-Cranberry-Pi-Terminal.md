Hint Provided: https://www.youtube.com/watch?v=ZIOw_xfqkKM

You can find all the syntax of grep I used here: 
   1. https://www.computerhope.com/unix/ugrep.htm
   2. https://www.tecmint.com/wc-command-examples/
When we open the terminal, we see:
![terminal6](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/elf6.PNG)

step 1 is to list the current directory with ls -la to see what is there.
![elf6lsla](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/elf6lsla.PNG)

We can see evtx file. .evtx file is a windows events log file which is not human readable. 
In order to read the .evtx file, we have to convert it to either XML, CSV or JSON file.
We will convert .evtx file to XML file using the evtx_dump.py python file. To do so we got to use

**"python evtx_dump.py ho-ho-no.evtx > readable.xml"**

In the objective of this terminal, it says it is filled with failure and success. 
So I'm going to try grepping "4624" which is the Windows Event code for successful log in.

Using the grep command, we can find all of the ones with "4624". 
**"cat readable.xml | grep -n 4624"**

![grep1](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/grep1.PNG)

Now we can see the line numbers it contains 4624. 

From here, we can use -A and -B to make our search easier.



