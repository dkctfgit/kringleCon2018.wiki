Hint Provided: 
   1. https://www.owasp.org/index.php/SQL_Injection_Bypassing_WAF#Auth_Bypass
   2. https://www.the-qrcode-generator.com/

Objective Description can be found in the image below 

![obj6](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/obj6.PNG)

Download link for the sample badge:

https://www.holidayhackchallenge.com/2018/challenges/alabaster_badge.jpg

Use the scanner from this website below as the one via upstairs scan-o-metric cuts out the terminal.

https://scanomatic.kringlecastle.com/index.html?challenge=qrcode&id=601b32cf-385e-4160-854c-03ee1efcf951

When you open the scan-o-metric link, this will show

![scanometric](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/scanometric.PNG)

As this task is a SQL injection, I deicded to generate QR code that contains "'". 
"'" is one of the simple SQL injection to test SQL injection vulnerability. 

Go to QR code generator link above and type "'" and generate QR code. Make sure to save it in PNG format.
After creating the QR code, click the USB button on the scan-o-meter and upload the QR code. Then it will show you an interesting error that shows it is vulnerable to SQL injection.

Where it says: **EXCEPTION AT (LINE 96 \"user_info = query(\"SELECT first_name,last_name,enabled FROM employees WHERE authorized = 1 AND uid = '{}' LIMIT 1\".format(uid))\"): (1064, u\"You have an error in your SQL syntax; check the manual that corresponds to your MariaDB server version for the right syntax to use near '--' LIMIT 1' at line 1\")**

![sqlvulnerability](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/sqlvulnerabilty.PNG)

It seems like something in that bracket "{}" next to UID is missing. 
When you read the error message, it says select fist name, last name and "enabled" from employee where authorized = 1 (positive). 

From the message, it seemed uid should contain first name, last name and enabled function. Using "''' OR enabled#'" worked and successfully injected to bypass the scan-o-meter.

NOTE: # was used to comment out hte rest of the sql after this line.

![obj6solved](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/obj6solved.PNG)



