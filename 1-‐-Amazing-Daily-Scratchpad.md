## Amazing Daily Scratchpad for Linux Commands and Configs

### ***Tuesday, September 29, 2026***
```bash
Bash scripting


```


***
### ***Tuesday, August 4, 2026***
```bash
du (displays disk usage of current directory)
du -ha
du -s
du -sh ~/Documents
du -h --max-dept=1

ls -lt (sorts by timestamp)
ls -lt /etc | head -5

cd - (toggles to the last used working directory)
cd ../.. (move up two directories)

tree /etc | head -50
tree -L 2 /var/log

```
***
### ***Thursday, July 23, 2026***
user_management
```bash
passwd (change password of currently logged in user)
sudo passwd cgriswold (change password of another user)
sudo useradd -r sysuser (-r designates system user)
cat /etc/passwd | grep sysuser
grep sysuser /etc/passwd

```
***
### ***Wednesday, July 22, 2026***
```bash
sudo useradd -m -G sudo -s /bin/bash cgriswold
sudo usermod -aG sudo cgriswold
sudo usermod -s /bin/bash cgriswold (Change default shell)
sudo usermod -L cgriswold (Lock account)
sudo usermod -U cgriswold (Unlock account)
sudo deluser cgriswold (removes user only, keeps home directory)
sudo deluser --remove-home cgriswold (removes user and home directory)
sudo userdel cgriswold
sudo userdel -r cgriswold

```
***
### ***Tuesday, July 21, 2026***
user_management
```
ls -h /home
cat /etc/passwd
cat /etc/passwd | grep slewis
cat /etc/passwd | grep cgriswold
sudo useradd cgriswold
sudo useradd -m cgriswold

```
***
### ***Monday, April 20, 2026***
Show info about the OS, kernel, etc.
```bash
cat /etc/os-release
hostnamectl
lsb_release -a
lsb_release -d
lsb_release -r
uname -r
uname -a
```

```bash
ls -lah
!!
```
***
### ***Thursday, June 25, 2026***

```
sudo apt install arp-scan
sudo arp-scan --localnet --interface=ens33
```
OR

```
sudo apt install nmap
sudo nmap -sn 192.168.1.0/24
```

***
### ***Wednesday, June 24, 2026***

Use this command to create the iso file (seed.iso) for cloud-init
```
genisoimage -output seed.iso -volid cidata -joliet -rock user-data meta-data
```

Search for locally generated key. Generate a new key pair. View and copy the public key for sharing on other hosts and for verifying your host identity and authorizing your host.
```
ls -lah ~/.ssh
ssh-keygen -t ed25519
cat ~/.ssh/id_ed25519.pub
```


***
