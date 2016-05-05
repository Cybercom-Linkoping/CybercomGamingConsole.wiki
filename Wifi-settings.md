# Guide to configure wifi
1. Uninstall package network-manager (sudo apt-get remove network-manager)  
2. Edit file /etc/network/interfaces as priviledged user (sudo) and add/change section for wlan0:  
`auto wlan0`  
`iface wlan0 inet dhcp`  
`pre-up wpa_supplicant -Dwext -i wlan0 -c /etc/wpa_supplicant/wpa_supplicant.conf -B`    
3. Create/edit file /etc/wpa_supplicant/wpa_supplicant.conf and add a section for your network (ssid and password):  
`network={`  
`  ssid="PiRouter"`  
`  psk="RaspberryPi123"`  
`}`  
For more settings, see <http://linux.die.net/man/5/wpa_supplicant.conf>