       $host -t ns [domain name] | cut -d " " -f 4
       root@kali:/opt# host -t ns google.com | cut -d " " -f 4
       ns4.google.com.
       ns3.google.com.
       ns1.google.com.
       ns2.google.com.

***
       $host -l [domain name] [ns server domain name]
 
       root@kali:/opt# host -l google.com ns1.google.com
       Using domain server:
       Name: ns1.google.com
       Address: 216.239.32.10#53
       Aliases: 
 
       ; Transfer failed.