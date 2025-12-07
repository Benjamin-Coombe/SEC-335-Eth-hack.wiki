### Access
To first access metasploit run the command `msfconsole` from my research running it as sudo has no real impact for general use.

### Searching for exploits
To search for exploits to use use the `search` command followed by your key words ie `search apache` .You can also use this with grep an example being `grep 2018 search phpmyadmin`

### Prepping for use
Before you run an exploit you must make sure that all of the exploits options are configured do this by running the `options` command. this should bring up a list of all options that need to be configured. You can configure these options by running `set OPTION PARAMETER` for example `set RHOSTS 10.0.5.28` After all options have been filled you are able to run the command `exploit` to start the chosen attack.


### Reflection
Metasploit makes things really easy to attack but removes most of the user connection to what is happening, as the lab says people who are only good at using premade scripts are not really good at attacking. Exploits that are worked on by hands are harder to make but are easier to troubleshoot as well as modify to fit more cases, they also allow you to have a deeper meaning of the way things work.