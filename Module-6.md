* How to grab password hashes, Can you extend the example to grab only those shadow accounts that have a hash? Some lines don't even have a hash.</br>
     * To grab a password hash you first need access to an administrator account, with the privileges that this gives you, go to the /etc/shadow directory. Here all of the user account passwords are hashed.
* The format of the shadow file, with emphasis on username, algorithm, salt and hash.  </br>
     * I used the following image to understand the syntax behind etc/shadow. The first part, number 1 is the account username. The next part is the password, this is split into three parts the id which is in the first set of dollar signs this identifies the hashing algorithm that is being used. The next part is the salt , the salt is a random string of letters added to the password before its hashed to increase security. This is located between the second set of dollar signs. The third set of characters within the third of dollar sign and the first color is the actual hashed password. The third segment represents the last password change, this is expressed in the number of days since January first 1970. The fourth and fifth segment represent password length the 4 is the minimum amount of characters, with 5 being the maximum. 6 is the number of days before the password expires if there is a date. Not shown are segments 7 and 8, seven being the number of days after the password expiration date is the account to be disabled. 8 is the date of account expiration this is once again is expressed in the number of days since January first 1970 <br/> ![alt](https://www.cyberciti.biz/faqs/uploaded_images/shadow-file-718705.png)
* The use of unshadow</br>
     * sda
* Cracking with john
     * sda
* Cracking with hashcat
     * sda