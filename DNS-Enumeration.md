## Port Scanner Script
- script that uses the timeout command to check for an open port on all hosts in /24.
- code for [script](https://github.com/jude-lindale/SEC-335-01/blob/main/week3/portscanner2.sh)

## DNS Reverse Lookup
- reverse DNS lookup using:

       nslookup 10.0.5.21 10.0.5.22
 
- script that performs a reverse DNS lookup on all hosts on a network, when given the DNS server to use, and returns all resolvable hosts with the host name. the code The [code](https://github.com/jude-lindale/SEC-335-01/blob/main/week3/dns-resolver.sh)

## Using Nmap to find DNS servers
- used the command:

        sudo nmap -Pn -p 53 10.0.5.0/24 --open -oG dns-servers2.txt

- This command checks port 53 on hosts in the 10.0.5.0/24 network. It only outputs the hosts with the port open and outputs into dns-servers2.txt. The grep command to output the wanted information:

       cat dns-servers2.txt | grep -v dns-servers2.txt ';' | grep -F -o "10.0.5.22"

## Reverse lookup with nmap

- used nmap for a reverse lookup on 10.0.5.0/24 the command:

        sudo nmap -sL 10.0.5.0/24 --dns-servers 10.0.5.22 | grep "shire" | cut -b 22-

- This command uses grep to choose the lines to output and uses cut show the wanted information

## Zone Transfer

- used the command:

        dig @8.8.8.8 +short NS zonetransfer.me 

- The output returned "nsztm1.digi.ninja" and "nsztm2.digi.ninja"

- then I used the commands:
 
        dig axfr @nsztm1.digi.ninja zonetransfer.me > zt.txt 
        dig axfr @nsztm2.digi.ninja zonetransfer.me >> zt.txt 

- to attempt a zone transfer to then output the results zt.txt 

- then using 'grep' with regex I was able to parse out the zt.txt file to show the hostname and it associated IP 

       cat zt.txt | grep -E '[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}' | awk {'print $1","$5'} | grep -v ";" 

## [Reflection](https://github.com/jude-lindale/SEC-335-01/wiki/Lab-Reflection)

## DNS Enumeration and Resolution
### [nmap](https://github.com/jude-lindale/SEC-335-01/wiki/Nmap)
### [nslookup](https://github.com/jude-lindale/SEC-335-01/wiki/nslookup)
### [powershell](https://github.com/jude-lindale/SEC-335-01/wiki/powershell)













