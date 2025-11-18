## Things learned
In this lab I learned that I need to pay more attention to file names and spelling, most of my struggle on this lab was from that. 
### Commands Used
The first command that I used was `nmap` specifically I used the command `nmap -sV -O -A 10.0.5.2.5` nmap with these flags shows all of the services that have open ports and what version they are.<br/>
The second command that I used was `ftp 10.0.5.25` this was to connect to the ftp server to eventually upload a file. The table bellow contains most of the commands that work with vsftp the ones that I personally uses are bolded.<br/>

Command | Category | Description
-- | -- | --
open <host> | Connection | Connects to the specified FTP server.
user <username> | Connection | Sends the username for login.
pass <password> | Connection | Sends the password for login.
bye or quit | Connection | Closes the connection and exits the FTP client.
**`ls or dir`** | Navigation | Lists files and directories on the remote server.
**`cd <dir>`** | Navigation | Changes the current directory on the remote server.
`cdup` | Navigation | Changes the remote directory to the parent directory.
`lcd <dir>` | Local File Mgt. | Changes the current directory on the local machine.
`get <file>` | Transfer | Downloads a single file from the remote server.
`mget <files>` | Transfer | Downloads multiple files from the remote server.
**`put <file>`**| Transfer | Uploads a single file to the remote server.
`mput <files>` | Transfer | Uploads multiple files to the remote server.
`delete <file>` | File Mgt. | Deletes a file on the remote server.
`mkdir <dir>` | File Mgt. | Creates a new directory on the remote server.
`rmdir <dir>` | File Mgt. | Deletes an empty directory on the remote server.
`rename <old> <new>` | File Mgt. | Renames a file or directory on the remote server.
`binary or bin` | Transfer Mode | Sets the transfer type to binary (essential for non-text files).
`ascii` | Transfer Mode | Sets the transfer type to ASCII (for plain text files).
`hash` | Misc | Turns on/off printing # marks for data transfer status.
`help or ?` | Misc | Displays local FTP client help information.

The third command that was used was `curl` curling the remote system with the file path of the uploaded php reverse shell, then appending a command at the end resulted in confidential data being accessible such as /etc/passwd.

The final command that was used is to `ssh` into the remote server as the authorized user with the information that was gleaned previously.

# How to be better
First and Foremost I would secure the way that we gained entry in the lab, the FTP server. Allowing people to anonymously upload files onto the server and then be able to run them causes an immeasurable amount of vulnerabilities. The second thing that I would do is block reverse shell attacks, as that is what we used to gain deeper access into the system. Disabling dangerous functions like the ones used would also improve security `exec(), shell_exec(), passthru(), system(), proc_open(), pcntl_exec(), eval(), and assert()`. File filtering and input sanitation would also help in both regards. Making so that the files from the file server and those attached to the web server are kept separate would also help with security. One of the largest things that would improve security would be to not have the username and password of an authorized user in plane text in a file that is easily accessed.

<details>
<summary>Gleaned info</summary>
<br>

|service|username| password
--|-- | --
ssh |peregrin.took| 1Tookie
mysql |Pippin|palentir|
</details>