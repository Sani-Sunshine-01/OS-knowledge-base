💡💡 Before upgrading on new version BACKUP ALL DATA ❗❗❗

I upgraded to Ubuntu 24.04 (from Ubuntu 22.04) and I get a big problem!

After rebooting and login on my account I saw white background with message "Oh no! Something went wrong!". I tried to Log out, but it was not successful. I tried to restart, but even that didn't help.

Solutions I read and tried during the process, included next steps:

1. Before Log out, press next CTRL+ALT+F3. Login with your credentials and password.

Execute commands (of your wifi is disabled, then plug-in cable)

    sudo apt-get update && sudo apt-get upgrade

    sudo dpkg --configure -a

    sudo apt-get clean && sudo apt-get autoremove 

    sudo reboot 

2. If these steps doesn't resolve your problem, then execute these commands. Use again CTRL+ALT+F3

        sudo apt --fix-broken install

        sudo dpkg --configure -a 

        sudo apt-get update

        sudo reboot 


💡TIP Additional which worked for others is command: 

    sudo apt reinstall ubuntu-desktop


This solution is published on blog  [dev.to](https://dev.to/justplegend/error-after-upgrade-on-ubuntu-2404-oh-no-something-went-wrong-1840) in December, 2025 and it helped over 16.00 thousand people! 

![Statistic-from-DEV-blog-for-article](/linux/images/error-ubuntu-upgrade.png)