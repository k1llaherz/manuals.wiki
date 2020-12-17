Welcome to the manuals wiki!
psql3.erp.sebo.md
root@psql1:~# gdisk /dev/sdb
GPT fdisk (gdisk) version 1.0.1
Partition table scan:
  MBR: protective
  BSD: not present
  APM: not present
  GPT: present
Found valid GPT with protective MBR; using GPT.
Command (? for help): p
Disk /dev/sdb: 4445962240 sectors, 2.1 TiB
Logical sector size: 512 bytes
Disk identifier (GUID): B7AFAA94-7BEF-4794-81B1-18EE94402A28
Partition table holds up to 128 entries
First usable sector is 2048, last usable sector is 3816816606
Partitions will be aligned on 2048-sector boundaries
Total free space is 0 sectors (0 bytes)
Number  Start (sector)    End (sector)  Size       Code  Name
   1            2048      3816816606   1.8 TiB     8300  Linux filesystem
Command (? for help): x
Expert command (? for help): e
Relocating backup data structures to the end of the disk
Expert command (? for help): m
Command (? for help): w
Final checks complete. About to write GPT data. THIS WILL OVERWRITE EXISTING
PARTITIONS!!
Do you want to proceed? (Y/N): y
OK; writing new GUID partition table (GPT) to /dev/sdb.
Warning: The kernel is still using the old partition table.
The new table will be used at the next reboot or after you
run partprobe(8) or kpartx(8)
The operation has completed successfully.
root@psql1:~# partprobe
Warning: Not all of the space available to /dev/sdb appears to be used, you can fix the GPT to use all of the space (an extra 2014 blocks) or continue with the current setting?
root@psql1:~# gdisk /dev/sdb
GPT fdisk (gdisk) version 1.0.1
Partition table scan:
  MBR: protective
  BSD: not present
  APM: not present
  GPT: present
Found valid GPT with protective MBR; using GPT.
Command (? for help): p
Disk /dev/sdb: 4445962240 sectors, 2.1 TiB
Logical sector size: 512 bytes
Disk identifier (GUID): B7AFAA94-7BEF-4794-81B1-18EE94402A28
Partition table holds up to 128 entries
First usable sector is 2048, last usable sector is 4445960192
Partitions will be aligned on 2048-sector boundaries
Total free space is 629143586 sectors (300.0 GiB)
Number  Start (sector)    End (sector)  Size       Code  Name
   1            2048      3816816606   1.8 TiB     8300  Linux filesystem
Command (? for help): d
Using 1
Command (? for help): p
Disk /dev/sdb: 4445962240 sectors, 2.1 TiB
Logical sector size: 512 bytes
Disk identifier (GUID): B7AFAA94-7BEF-4794-81B1-18EE94402A28
Partition table holds up to 128 entries
First usable sector is 2048, last usable sector is 4445960192
Partitions will be aligned on 2048-sector boundaries
Total free space is 4445958145 sectors (2.1 TiB)
Number  Start (sector)    End (sector)  Size       Code  Name
Command (? for help): n
Partition number (1-128, default 1):
First sector (2048-4445960192, default = 2048) or {+-}size{KMGTP}:
Last sector (2048-4445960192, default = 4445960192) or {+-}size{KMGTP}:
Current type is 'Linux filesystem'
Hex code or GUID (L to show codes, Enter = 8300):
Changed type of partition to 'Linux filesystem'
Command (? for help): p
Disk /dev/sdb: 4445962240 sectors, 2.1 TiB
Logical sector size: 512 bytes
Disk identifier (GUID): B7AFAA94-7BEF-4794-81B1-18EE94402A28
Partition table holds up to 128 entries
First usable sector is 2048, last usable sector is 4445960192
Partitions will be aligned on 2048-sector boundaries
Total free space is 0 sectors (0 bytes)
Number  Start (sector)    End (sector)  Size       Code  Name
   1            2048      4445960192   2.1 TiB     8300  Linux filesystem
Command (? for help): w
Final checks complete. About to write GPT data. THIS WILL OVERWRITE EXISTING
PARTITIONS!!
Do you want to proceed? (Y/N): Y
OK; writing new GUID partition table (GPT) to /dev/sdb.
Warning: The kernel is still using the old partition table.
The new table will be used at the next reboot or after you
run partprobe(8) or kpartx(8)
The operation has completed successfully.
root@psql1:~# partprobe
Warning: Not all of the space available to /dev/sdb appears to be used, you can fix the GPT to use all of the space (an extra 2014 blocks) or continue with the current setting?
root@psql1:~# lsblk
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
sda      8:0    0  232G  0 disk
|-sda1   8:1    0  228G  0 part /
`-sda2   8:2    0    4G  0 part [SWAP]
sdb      8:16   0  2.1T  0 disk
`-sdb1   8:17   0  2.1T  0 part /pg
sr0     11:0    1 1024M  0 rom
root@psql1:~# resize2fs /dev/sdb1
resize2fs 1.42.13 (17-May-2015)
Filesystem at /dev/sdb1 is mounted on /pg; on-line resizing required
old_desc_blocks = 114, new_desc_blocks = 133
The filesystem on /dev/sdb1 is now 555744768 (4k) blocks long.
root@psql1:~# df -h
Filesystem      Size  Used Avail Use% Mounted on
udev            7.9G     0  7.9G   0% /dev
tmpfs           1.6G  170M  1.5G  11% /run
/dev/sda1       225G  6.0G  209G   3% /
tmpfs           7.9G  8.0K  7.9G   1% /dev/shm
tmpfs           5.0M     0  5.0M   0% /run/lock
tmpfs           7.9G     0  7.9G   0% /sys/fs/cgroup
/dev/sdb1       2.1T  1.4T  647G  69% /pg
tmpfs           1.6G     0  1.6G   0% /run/user/33361
tmpfs           1.6G     0  1.6G   0% /run/user/33366
