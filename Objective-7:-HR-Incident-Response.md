Hint Provided: 
   1. https://www.youtube.com/watch?v=Z3qpcKVv2Bg
   2. https://www.owasp.org/index.php/CSV_Injection

Objective Description can be found in the image below

![obj7](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/obj7.PNG)

Link to the website: https://careers.kringlecastle.com/

First step is first, try making a fake account and submitting some csv file to the website. 
When you submit the csv file, it gives you a critical information: 

"If you are accepted, you will be added to our secret list of potential new elf hires located in C:\candidate_evaluation.docx" (They did tell us in the objective but this also shows us this)

![obj7p1](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/obj7p1.PNG)

Since we want to fetch the document and we know where in private folder the file is located, we have to move the file from the private folder to a public folder. 

Usually, easy way of checking public folder is adding /public/ at the end of the URL: https://careers.kringlecastle.com/public/ 

When we do that, website comes up with 

![obj7p2](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/obj7p2.PNG)

So since we know we have to copy a file, windows command that can help us to inject to get the file there will be using the **copy**

Since we have to use csv injection in this challenge, do note that if you use Microsoft Excel to write a cmd code and execute it, it will give you an error after 1 use where your injection code dissapears and becomes #REF. So if you are using Windows, please use notepad and then save the .txt file as .csv file.

Since I know I have to use the copy command, copy command works like this: copy filesource fieldest

So in my notepad, I used **=cmd|'/C copy C:/candidate_evaluation.docx C:\careerportal\resources\public\whoa.docx' !A1** 

This syntaxes can be found in hints and other csv injection websites for details. But we will be moving the cadidate_evaluation.docx to the public folder as whoa.docx.

Once you submit the csv with the injection code, wait around 20 seconds or 1 minute to be safe. 
After that, change the url to https://careers.kringlecastle.com/public/whoa.docx

This will then download the file and then open it. In the text, it says Krampus is linked with cyber terrorist organisation **Fancy Beaver**

![obj7solved](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/obj7solved.PNG)







 
