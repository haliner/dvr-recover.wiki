28 September 2017

Had some problems getting dvr-recover to work with windows 10

This is my procedure that is known to work

Found an old PC with IDE cable and installed Ubuntu desktop 12.04. Make sure your PC is connected to your network and enable openssh-server. Either use command line on the Ubuntu desktop or make remote connection with putty. After I installed the operation system I connected the drive from the DVR to be recovered into the Ubuntu PC. 

`sudo apt-get update`

`sudo apt-get upgrade`

`sudo apt-get install openssh-server`

Check which drives are connected

`sudo fdisk -l`

Make a drive copy

` sudo dd if=/dev/sdb of=disk.img bs=10M`

Install dvr-recover via Git

` sudo apt-get install git`

` git clone https://github.com/haliner/dvr-recover.git`

`cd dvr-recover/`

` python dvr-recover.py setup`

`user@user-System-Product-Name:~/dvr-recover$ python dvr-recover.py setup`
`input_file: /home/user/disk.img`
`export_dir: /tmp/export`
`blocksize: 2048`
`min_chunk_size: 25600`
`max_create_gap: 90000`
`max_sort_gap: 90000`
`user@user-System-Product-Name:~/dvr-recover$`


















