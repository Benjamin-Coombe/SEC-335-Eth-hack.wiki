## DNS enumeration
At its base DNS enumeration is the process of gathering detailed information about a domain's DNS records to understand its infrastructure, identify subdomains, IP addresses, mail servers, and other host information for tasks like penetration testing, network mapping, and threat intelligence.
## Commands
 In this lab we used some commands that we have used previously such as `nslookup` and `nmap` but we also used some new ones. One of the new commands we used is `dig` or Domain Information Groper. It retrieves information about DNS name servers. In our case we used it with the following syntax `dig axfr xxx.xxx.xxx.xxx`. We also used the dig command against a learning tool called zonetransfer.me, this tool shows how dangerous unprotected DNS can be and the information that can be gleaned from it.

### Script
[script](https://github.com/Benjamin-Coombe/SEC-335-Eth-hack/blob/main/week3/dns-resolver.sh)