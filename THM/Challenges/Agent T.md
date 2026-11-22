An easy challenge looking into a vulnerable website and how it responds.

First step is to enumerate the target with an nmap scan to understand what our target is running and any open ports:

```sh
nmap -sCV 10.81.129.85
```

Result:
![](Attachments/Pasted%20image%2020261122213809.png)

From this scan we have identified a website running on the default http port 80, we have also more importantly found a version number PHP 8.1.0-dev this can be used to google for workable exploits.

Using `searchsploit` we are able to uncover an exploit for this version allowing for RCE (remote command execution), and after running the script we gain a shell on the server and are already running as root. The exploit found can be viewed [here](https://www.exploit-db.com/exploits/49933)

![](Attachments/Pasted%20image%2020261122215724.png)![](Attachments/Pasted%20image%2020261122215743.png)

As this is a non-interactive shell we can't simply cd our way instead using the find command we can locate the flag.txt file and extract it. In a real world pentest this would allow us total control over the website and server, usually the website would be running as a lower privileged user. An attacker could dump password hashes or data and even modify the website for more advanced exploitations using the trust of the website against the users.

![](Attachments/Pasted%20image%2020261122220038.png)