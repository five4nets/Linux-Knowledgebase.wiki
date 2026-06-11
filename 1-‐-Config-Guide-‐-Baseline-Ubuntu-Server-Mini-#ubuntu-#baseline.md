

***

# 🚀 Baseline configuration for Ubuntu Server


```bash
sudo apt update -y && sudo apt upgrade -y


sudo apt install btop -y
sudo apt install tree -y
sudo apt install nano -y
sudo apt install suckless-tools -y
sudo apt install net-tools -y

# Should already be installed in Ubuntu 24.04
#sudo apt install net-tools -y
#sudo apt -y install NetworkManager NetworkManager-tui

# Install Webmin
# https://webmin.com/download/
curl -o webmin-setup-repo.sh https://raw.githubusercontent.com/webmin/webmin/master/webmin-setup-repo.sh
su
sh webmin-setup-repo.sh
sudo apt install webmin usermin
https://<Your-Server-IP>:10000
#turn off firewall
#login as root