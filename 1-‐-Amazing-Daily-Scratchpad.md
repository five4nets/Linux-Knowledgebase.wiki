## Amazing Daily Scratchpad for Linux Commands and Configs

***

_Tuesday, July 21, 2026_

```
hostnamectl
```

***
_Thursday, June 25, 2026_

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

_Wednesday, June 24, 2026_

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
