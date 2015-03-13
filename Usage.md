## Config file
The config file contains all configuratin options. The default location is under /etc/default, but you can also specify a location as first parameter. Every option is explained in detail in this file.

## LVM
If you want to use the "Backup_VG" feature you need a host installed on lvm ([http://www.redhat.com/magazine/009jul05/features/lvm2/](some info)). The snapshot function of lvm allows a complete live backup of any data on a logical volume. Since lvm snapshots need to be stored somewhere, your volume group needs to have some free space.

Output of vgs on one of my systems:
<pre>vgs
  VG        #PV #LV #SN Attr   VSize  VFree
  VG_System   1   4   0 wz--n- 14,90g 4,56g</pre>

This example shows that the volume group VG_System is 14,90G large and has 4,56G free space. Within this free space, a snapshot can be created. The snapshot size depends on how much data you expect to change while the snapshot exists. A 2G snapshot will be lost, if more than 2G data is changed on the snapshoted volume. For a normal system backup 2G is probably enough. The script will backup the volumes in order not simultaneously, which means for five volumes in a volume group you need only 1x2G.

## SSH
The backups can be stored on a remote server, which must be reachable via ssh. Unless you want to type a password for every backup you do, it is advised to setup ssh public key authentication. Also you should create a dedicated backup user on your remote server. If everything is up and running, create a connection to your backup server and accept the ssh fingerprint. This has to be done only once.
It is also possible to send the backups unencrypted via netcat or backup them to a local directory. Even if you send them unencrypted, you still need to setup SSH public key authentication with your remote server. Otherwise the script won't be able to open the necessary ports.

## Output
Default, the script will only write errors and "Backup successful!" at the end of a backup to stdout (or stderr). If you need a more verbose output, you can turn on verbose logging by setting 'VERBOSE=1' in the config file. The verbose output also goes to stdout.

## Nagios Plugin
You can monitore the success of backups via nagios. Look at the usage of the plugin, to get further informations.