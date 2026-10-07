Adding a virtual disk in VMWare Workstation to an Ubuntu VM.

1. Go to "Settings" for the VM
2. Click on the "Hardware" tab.
3. Click on "Add"
4. Hard Disk>Next, SCSI>Next, Create a new virtual disk>Next
   Enter maximum disk size>click Store virtual disk as single file>Next
   Name the disk or accept the default>Finish
5. In Ubuntu terminal type:
	echo "- - -" | sudo tee /sys/class/scsi_host/host*/scan
6. Type lsblk. Make note of the new drive name, i.e. sdb
7. Create a partition. Run fdisk on your new disk.
	sudo fdisk /dev/sdb
	Type F to view free space
	Type n to add a new partition
	Type n for a new partition, press Enter for the default primary partition.
	Press Enter twice to accept the default first and last sectors.
	Type w and press Enter to write the changes to the disk and exit.
8. Format the partition.
	Run this command: 
	  sudo mkfs.ext4 /dev/sdb1
9. Mount the disk.
	Create a mount point:
		sudo mkdir -p /mnt/lemonade
	Mount the partition to that folder:
		sudo mount /dev/sdb1 /mnt/lemonade
	Verify it is mounted and check available space:
		df -h
10. Make the mount peristent.
	Set access permissions:
		sudo chown -R $USER:$USER /mnt/lemonade
	Find the UUID of the partition:
		sudo blkid /dev/sdb1
		a2cd4b62-c03c-4583-a247-ebd72cbf5d1e
	Open the fstab file:
		sudo nano /etc/fstab
	Add this line to the end of the fstab file:
		UUID=a2cd4b62-c03c-4583-a247-ebd72cbf5d1e /mnt/lemonade ext4 defaults 0 2
11. Remove mount and delete drive/partition.
	Remove UUID from /etc/fstab:
		sudo nano /etc/fstab
		systemctl deamon-reload
	Unmount folder/drive:
		sudo umount /dev/sdb1
		OR: sudo umount /mnt/lemonade
	
		

