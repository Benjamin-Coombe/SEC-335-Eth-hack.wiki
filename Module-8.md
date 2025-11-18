## What is Weevely
Weevely is program that that generates a encrypted php webshell. In previous labs we created simple webshells that had no form of encryption. When you cat a php file that weevely created it looks like this. 
<img width="1082" height="178" alt="image" src="https://github.com/user-attachments/assets/8125fdc9-7bc2-441a-84fb-45f3a7dcb08c" />
<br/>
<br/>
The webshell that we used for the last lab looks like this when cated <br/>
<img width="636" height="295" alt="image" src="https://github.com/user-attachments/assets/e8b7a463-b5b7-4694-bbd7-d12192d19f83" />
<br/>
Using weevely provides some extra "stealth" when used its [kali.org](https://www.kali.org/tools/weevely/) site states that "Weevely is a stealth PHP web shell that simulate telnet-like connection. It is an essential tool for web application post exploitation, and can be used as stealth backdoor or as a web shell to manage legit web accounts, even free hosted ones."

## Troubleshooting
First and foremost telnetlib is currently depreciated, because of this when weevely is run it will throw an error saying no module named 'telnetlib' to remedy this run the command **`sudo pip install telnetlib3 --break-system-packages`** depending on the user you may not need sudo permissions.<br/>
The next step in fixing the configs is to run the command **`sudo nano /usr/share/weevely/modules/backdoor/tcp.py`** next you need to change line 6 to say **`telnetlib3`** instead of **`telnetlib`** it should look like the image below.<br/>
<img width="758" height="202" alt="image" src="https://github.com/user-attachments/assets/f75a82ba-3349-4281-ba83-5324254ad9dc" />

## Usage
First you need to generate a webshell to do this run the command **`weevely generate PASSWORD /where/the/webshell/is/stored.php`** this generates the webshell in the specified path with the given password.<br/> In this lab we then had to upload the file to the server that we were attacking, see the [Previous lab](https://github.com/Benjamin-Coombe/SEC-335-Eth-hack/wiki/Module-7) on how to do so.<br/>
Next run the command **`weevely /where/the/webshell/is/stored.php PASSWORD`** this command creates the reverse shell session that allows you to run commands against the server completing the "attack".