# suid and world writable hunting techniques

## Effective User

       #include <stdlib.h>
       #include <pwd.h>
       #include <stdio.h>
       #include <unistd.h>

       /*
       SEC335 Illustrate SUID Programs
       * based on: https://stackoverflow.com/questions/8953424/how-to-get-the-username-in-c-c-in-linux
       * Make sure run the following
       * sudo chown root:root nameofprogram
       * sudo chmod u+s nameofprogram

       * makes a **.c program**
       */

       int main(int argc, char *argv[])
       {
         struct passwd *pw;
         uid_t uid;
 
         uid = geteuid ();
         pw = getpwuid (uid);
         if (pw)
           {
             puts (pw->pw_name);
             exit (EXIT_SUCCESS);
           }
         else
         {

- Run these commands to find the effective user:
      
       gcc <nameofprogram> -o <nameofprogram>
       ./<nameofprogram>

- gcc compiles the program
- sudo ./nameofprogram you will return root

- These command changes the owner to root and changes the program suid to binary

       sudo chown root:root <nameofprogram>
       sudo chmod u+s <nameofprogram>

## Find command

- these commands are used to find suid programs across the kali box
       
       # this command finds files with -u=s and can be used to filter all writable files by
       find / -perm -u=s -type f 2>/dev/null

       # OR

       find / -user root -perm -4000 2>/dev/null

       # this command finds files with -o=w and can be used to filter all writable files by groups/users
       find /etc -perm -o=w -type f 2>/dev/null

       # this find command filters out proc and sys as it will provide a lot of noise and false positives and finds a world writable file
       find / -not -path "/proc/*" -not -path "/sys/*" -type f -perm -o=w 2>/dev/null