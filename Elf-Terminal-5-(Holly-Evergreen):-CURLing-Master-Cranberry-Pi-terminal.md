Hint Provided: https://developers.google.com/web/fundamentals/performance/http2/

Objective Description can be found in the image below
![obj5](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/obj5.PNG)

When we open the terminal, we see this
![elf5terminal](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/elf5terminal.PNG)

In the context, it says we can check their nginx.conf file which is located in etc/nginx.conf
Once we navigate to the file, and read the file we see
![nginxconf](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/nginxconf.PNG)

In the image, we can see that the server is configured in HTTP2 with listen 8080http2.

With this, we can try curl to the HTTP2 server using "curl --http2 http://localhost:8080/"

However, it displayed unreadable chracter outputs. 

![unknown](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/unknownerror.PNG)

After googling how to curl http2, I have found https://curl.haxx.se/docs/http2.html
There were two options. I have tried using --http2-prior-knowledge http://localhost:8080/ intead of --http2 as it enable use of HTTP/2 without HTTP/1.1 Upgrade.

"curl --http2-prior-knowledge http://localhost:8080/" which showed extra information.

![extrainfo](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/extrainfo.PNG)

Because it told us that we have to POST request to the URL with parameter of "status=on", the line became:
**"curl -d "status=on" --http2-prior-knowledge http://localhost:8080/"**

  -d: Send specified data in POST request. (https://gist.github.com/subfuzion/08c5d85437d5d4f00e58)

![elf5solved](https://github.com/dkctfgit/kringleCon2018/blob/master/KringleCon2018/solved.PNG)