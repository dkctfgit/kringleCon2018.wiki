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
So I'm going to try grepping "4625" which is the Windows Event code for failed log in.

Using the grep command, we can find all of the ones with "4625". 

**"cat readable.xml | grep -n 4625"**

![grep4625](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/grep4625.PNG)

Now we can see the line numbers it contains 4625. 

From here, we can use -A and -B to make our search easier as it can let us find after and before the line.
You will have to muck around with numbers for a bit. I started from 40, then I realised there are other different fields are shown as well. I found 37 was the best number for this.

**"cat readable.xml | grep -A 37 -B 1 4625"**

![4625part2](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/grep46252.PNG)

From this output, you can find few interesting facts.
   1. Password Spray failed between 13:03:36 to 13:05:39
   2. They use WorkstationName WIN-KCON-EXCH16
   3. There are multiple TargetUsername so we want to grep TargetUserName

So from this, now we can try using these data to find who was succesfully logged in between 13:03:36 to 13:05:39. As 4624 is the succeessful Windows Event Code.

Again, you will have to muck around with the A and B value. 

**cat readable.xml | grep "4624" -A 37 -B 1 | grep '"WorkstationName">WIN-KCON-EXCH16' -A 11 -B 30 | grep -E "13:03|13:04|13:05" -A 37 -B 1 | grep "TargetUserName"**

![grepresult](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/grepresult.PNG)

In the result, it is strange that Minty candycane is the only one with proper name.
Try ./runtoanswer the minty.candycane

![elf6solved](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/elf6solved.PNG)





