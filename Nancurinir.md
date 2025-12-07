# Lab 10.2 – Exploiting Nancurinir

## Target Discovery

Using our bash script that goes through a subnet and repeatedly uses nslookup to find the IP address and hostname of all active devices on the network. The code for the script is below.

Bash script not included in original document.

Screenshot: Target Discovery Output  
![](images/target-discovery.png)

---

## Vulnerability Discovery

To find vulnerabilities on Nancurinir, nmap was used—specifically the command below:

nmap -A 10.0.5.28

Screenshot: Nmap Scan Results  
![Nmap Scan Results](images/nmap-scan.png)

With the discovered information that the target device was running a web server, it was navigated to using a web browser.

Screenshot: Target Website  
![Target Website](images/target-website.png)

---

## Directory Enumeration

Dirb was then used on the IP address of the target to find any hidden accessible directories related to the web server. One important directory was found:

/phpmyadmin/

Screenshot: Dirb Scan Results  
![Dirb Scan Results](images/dirb-scan.png)

Without knowing the username or password, this interface was useless at the time.

Screenshot: phpMyAdmin Login Page  
![phpMyAdmin Login Page](images/phpmyadmin-login.png)

---

## Credential Discovery

Using the Inspect Tool on the home page, it was revealed that the embedded GIF was named:

shallnotpass.gif

Using this as the password for the PHP server with the username:

gandalf

This successfully logged us into the PHP server.

Screenshot: Inspect Element Showing GIF Name  
![Inspect Tool GIF](images/inspect-gif.png)

Screenshot: Successful phpMyAdmin Login  
![phpMyAdmin Dashboard](images/phpmyadmin-dashboard.png)

---

## Database Exploitation

Navigating to the users SQL database and then following the root account provided the hashed password of the root user.

Using any hash-cracking tool will retrieve the plaintext password. For speed and simplicity, an online tool was used in this case.

Screenshot: Root Hash in Database  
![Root Hash](images/root-hash.png)

Screenshot: Cracked Password  
![Cracked Password](images/cracked-password.png)

---

## Exploit Discovery with Searchsploit

Using searchsploit to find any applicable malware for the version of phpMyAdmin returned several results. The bottom option was used for Remote Code Execution (RCE).

Screenshot: Searchsploit Results  
![Searchsploit Results](images/searchsploit-results.png)

---

## Remote Access

Starting a listener on the host system allows a remote connection to the target system. After the following command is run:

Listener command not included in original document.

Using this command allows the found malware to work and execute the command located in the parentheses.

Screenshot: Listener Connection  
![Reverse Shell Connection](images/reverse-shell.png)

---

## Flag Capture

Navigating around the target system eventually allowed for both the user and root flags to be captured as required.

Screenshot: User Flag  
![User Flag](images/user-flag.png)

Screenshot: Root Flag  
![Root Flag](images/root-flag.png)

---

## Vulnerability mitigation
First and foremost do not have the password to your php admin account as the file name of your home page. Second do not have your root login stored in your sql database. Third segmentation of permissions would help this user.
