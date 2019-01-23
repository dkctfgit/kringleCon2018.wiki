Hint Provided: https://www.youtube.com/watch?v=ZIOw_xfqkKM

You can find all the syntax of grep I used here: https://www.computerhope.com/unix/ugrep.htm

When we open the terminal, we see:
![terminal6](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/elf6.PNG)

step 1 is to list the current directory with ls -la to see what is there.
![elf6lsla](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/elf6lsla.PNG)

We can see evtx file. .evtx file is a windows events log file which is not human readable. 
In order to read the .evtx file, we have to convert it to either XML, CSV or JSON file.
We will convert .evtx file to XML file using the evtx_dump.py python file. To do so we got to use

**"python evtx_dump.py ho-ho-no.evtx > readable.xml"**

In the objective of this terminal, it says there is a successful log-in. So I'm going to try grepping "4625" which is the Windows Event code for failed log in.


