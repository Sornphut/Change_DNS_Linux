# Change_DNS_Linux
nmcli connection show
sudo nmcli con mod "NAME" ipv4.dns "8.8.8.8 1.1.1.1"
sudo nmcli con mod "NAME" ipv4.ignore-auto-dns yes
sudo nmcli con up "NAME"
nmcli dev show | grep DNS
