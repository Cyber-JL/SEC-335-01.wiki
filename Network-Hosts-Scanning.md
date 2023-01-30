## Network Protocols
### TCP
- Transmission Control Protocol is the main protocol used in network infrastructure. Every application server uses TCP.
- TCP conducts a three-way handshake to establish a network connection.
   1. a TCP session is started by the client sending an SYS (synchronize) packet to the target server
   1. the server receives the SYN packet and sends an SYN/ACK (synchronize/acknowledge) packet to the client
   1. the client receives the SYN/ACK and completes the conversation by sending an ACK packet to the server
- network scanners use the TCP handshake to identify live hosts, open ports, and more.
### UDP 
-  User Datagram Protocol (UDP) is a connectionless network connection. In that the client and server are not guaranteed a packet transmission meaning there is no handshake.
### ICMP
- Internet Control Message Protocol (ICMP) is used for conectivity testing i.e. ping.
- ping uses ICMP  to test whether a host network is up and running (tracerout)
### ARP
- Address Resolution Protocol (ARP) translates an IPv4 addresses to a MAC address.
- Routers connect with each other over the internet through IP addresses (layer 3), but once the packet is inside your network, then an ARP table will be used using MAC addresses (layer 2). 

### Network Scanning
#### Identifying Live Hosts
- ping
- ARP

       arp‐scan [IP Address / Range]

- NMAP

       $nmap -sn [IP Address / Range]

#### Port Scanning and Services Enumeration
-  TCP Port SYN Scan

       $nmap -sS [IP address / Range]

- UDP

       $nmap -sU [IP Address / Range]
       $nmap -sU -T5 [IP Address / Range]

#### Basics of Using Nmap Scans 
- A quicker TCP scan

       $nmap –-top-ports 100 -T5 [IP Address / Range]

- To scan for the HTTP port 80 on the network

       $nmap -p 80 [IP Address / Range]

- both 

       nmap -p- -T5 10.0.0.1

### DNS Enumeration
#### DNS Brute‐Force
       #! /bin/bash
       #This script will brute force domain names
 
       #Prompt to user to enter the domain name
       read -p "Enter the domain name that you want to brute-force: " DOMAIN_NAME
 
 
       function check_domain(){
               #Execute the host command and extract the live subdomains
               results=$(host $SUB_DOMAIN | grep 'has address')
               #if not empty results
               if [[ -n $results ]]
               then
                      printf "Found $SUB_DOMAIN\n"
               fi
       }
 
       #read the dictionary file
       for sub in $(cat sub-d.txt)
       do
              SUB_DOMAIN=$sub.$DOMAIN_NAME
              check_domain
       done

### DNS Zone Transfer

       host -t ns [domain name] | cut -d " " -f 4
      

### DNS Subdomains Tools

       $fierce -dns [domain name]