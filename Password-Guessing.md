# NSLookup
## Deliverable 1.  Provide a screenshot that shows the lookup and reported hostname.
![2023-02-19 16_20_00-Lindale_Lab 5 1 - Password Guessing - Google Docs](https://user-images.githubusercontent.com/70959569/219975888-6adef7ae-8b5d-46c1-8206-4575aa0b54ef.png)


# Wordlists and Dictionaries

- Password-guessing tools use wordlists/dictionaries to test combinations of usernames and passwords. Many files are available to download but crawling websites is a useful way to gather words/usernames that may be uniquely associated with a particular organization.

## cewl
- The Custom Wordlist Generator(cewl) included in Kali, crawls websites and creates a custom wordlist.  Spend some time reading the man page.  You will need to play with the depth flag to single out a member's biography.  Cewl has some issues and we will work through them as they appear.


- Use cewl to create a custom wordlist for the shire bio pages of Frodo, Pippin, Bilbo and Samwise from http://10.0.5.21/bios.  Make sure you crawl the full page as opposed to the shortened version.

- In the interest of time, we will be making a small list.  To do so:
   - Pay attention to unique/interesting words
   - Passwords will come from Proper Nouns on the bio pages
   - Create a separate wordlist for each staff member member
   - Create a smaller variant of the original where you've trimmed out words that will not likely be a password. (The, and, is, from….)

![2023-02-19 16_25_01-kali01-ETHHACK-jude lindale](https://user-images.githubusercontent.com/70959569/219976114-7d89b148-07f9-425c-9c5f-d8a74fa0ac31.png)

- Once each list has been narrowed down continue

## Mangling the Wordlist
- Making variants of your list of plaintext words is useful.  Cagey users want an easy to remember password but they also want to obfuscate it just a bit to feel secure.

## rsmangler
- rsmangler is a tool that takes wordlists and "mangles" them by adding, leet speak, numbers, years, mix case, special characters and various other flags.

 - Read the man page for rsmangler: Note that switches disable certain "mangles" Select the 4-5 most unique words for each of the target users (so, create 4 lists total) Run rsmangler on each list - in the interest of time
   - password sizes will range from 9-12 characters (use min/max)
   - Ideally, you should have a list under 1,500 entries
   - The linux "wc" command (aka word count) can show you how many lines are in a file
   - Record the command you used
- Here's the instructor's source and mangled wordlist counts, you want to keep yours of similar size or smaller.

![2023-02-19 16_27_40-Lab 5 1 - Password Guessing - Google Docs](https://user-images.githubusercontent.com/70959569/219976237-9a6cc2da-d5e1-4abd-833a-b3747b047ed3.png)

## Password Guessing

Target Server: 10.0.5.21

- Deliverable 2.  Using what you have during the reconnaissance modules, run a scan to determine any listening tcp services to include the service versions.  Provide a screenshot of both your command and results.

![2023-02-19 16_28_36-Lindale_Lab 5 1 - Password Guessing - Google Docs](https://user-images.githubusercontent.com/70959569/219976273-22770033-bd90-4672-bfea-8801cfc1276e.png)

- Deliverable 3.  Let's see if we can get a little more information on your website such as hidden directories.  Research the dirb command and run it against the webserver.  Turn off recursion.   Provide a screenshot of anything secret you've found.

![2023-02-19 16_29_03-Lindale_Lab 5 1 - Password Guessing - Google Docs](https://user-images.githubusercontent.com/70959569/219976293-e4429773-10a8-4e89-9c35-06fcac796b7f.png)
![2023-02-19 16_30_02-Lindale_Lab 5 1 - Password Guessing - Google Docs](https://user-images.githubusercontent.com/70959569/219976338-1082ffc8-fc3f-4ea1-9198-a26ec06569a3.png)

- Deliverable 4.  Provide a screenshot that displays a prompt when attempting to access a protected directory.

![2023-02-19 16_30_35-Lindale_Lab 5 1 - Password Guessing - Google Docs](https://user-images.githubusercontent.com/70959569/219976371-d0dd5aee-9296-4092-8904-afc81b1564eb.png)

## Cracking the http password

- The usernames for our http password protected case will be just the first names for our characters.  Such as samwise, pippen, bilbo and frodo.

- Start with one of the group member's output lists from rsmangler to try and guess passwords on the target server.  


Deliverable 5.  For at least 3 shire staff, bypass authentication on the protected directory using the tool of your choice.  Provide screenshot(s) showing the tool execution and the guessed password. (Make sure you validate all of these work)

![2023-02-19 16_31_42-Lindale_Lab 5 1 - Password Guessing - Google Docs](https://user-images.githubusercontent.com/70959569/219976438-e871cb66-e664-4647-857e-13173ea752bc.png)

## Brute Forcing System Accounts

- Brute-forcing web logins can be much faster than some other services.  SSH, for example, will often tear-down sessions after 3 failed logins which can slow down password guessing attacks.

- The target server also has SSH login accounts for the same staff members though their names are formatted first.lastname. (pippin is a nickname (not a first name) and wouldn't be used) 

Deliverable 6.  Submit screenshots of your tool of choice reporting successful ssh password guesses of at least 3 member's linux accounts.

![2023-02-19 16_32_40-Lindale_Lab 5 1 - Password Guessing - Google Docs](https://user-images.githubusercontent.com/70959569/219976484-12f12855-abb1-4cd4-ac13-24e95f4befef.png)
![2023-02-19 16_33_03-Lindale_Lab 5 1 - Password Guessing - Google Docs](https://user-images.githubusercontent.com/70959569/219976498-0a8819ae-97ef-4d42-ba42-9bfc6c05a5eb.png)






