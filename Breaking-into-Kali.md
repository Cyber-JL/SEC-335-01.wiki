## Changing Boot Configuration
- reboot the kali box and press the space bar to get into the boot menu
- once in the boot menu press `e` or `enter` on Kali GNU/Linuz
- in the menu add `single init=/bin/bash` to the end of the line starting with linux

![2023-02-19 16_53_17-Assignment 5 1_ Breaking into Kali - SEC-335_ Eth  Hacking   Pen  Testing](https://user-images.githubusercontent.com/70959569/219977449-8ef50e27-7f32-423a-8efb-aa2770c0c5f2.png)

- Then press `Ctrl` and `X` to get to the terminal

## Set root Passwd
- once in the command terminal remount the root directory 

       mount -rw -o remount /
       passwd

- this will then let you reset the password for root
- once the password has been set run the following for the change to take place:

       sync
       umount /
- reboot and login as root