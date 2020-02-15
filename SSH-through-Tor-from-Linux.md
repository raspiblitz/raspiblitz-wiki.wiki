### On the Blitz:
* on 1.4RC-s now there is  script to create a hidden service on your blitz:  
`./config.scripts/internet.hiddenservice.sh ssh 22 22`  
* get the Hidden Service address to connect to with:  
`sudo cat /mnt/hdd/tor/ssh/hostname`  

### On the Debian based Linux Desktop (Ubuntu, Debian, MX Linux etc.):
* needs tor running on your desktop:  
`sudo apt install tor`
* might need to add:  
`sudo apt install torsocks` 

* ssh in with:  
`torify admin@HiddenServiceAddress.onion`