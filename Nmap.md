## -p
- the -p flag allows us to specify a port number
-  the nmap command below is used to scan a specified ip address on a specified port

 `sudo nmap ipaddress -p port#`

- the nmap command below is used when scanning against the rdp tcp port 

`sudo nmap ipaddress -p 3389`

## -sV
- the -sV flag is used to prob open ports to determine the service and version info of a specified port(s)

`sudo nmap -sV ipaddress -p port# `

## -A
- the -A flag is used to enable the detection of the targets OS, version, script scanning, and traceroute, this flag can be used on its own or with other flags as well

`sudo nmap -A ipaddress `

`sudo nmap -A ipaddress -p port# `


