## Config file
The config file contains all configuratin options. The default location is under /etc/default, but you can also specify a location as first parameter. Be sure to configure every option, which is tagged as 'Necessary'. Otherwise the script will throw errors. Every option is explained in detail in this file.

## LVM
To use this script you need a host installed on lvm ([http://www.redhat.com/magazine/009jul05/features/lvm2/](some info)). The snapshot of function lvm allows a complete live backup of any data on a logical volume. Since lvm snapshots need to be stored somewhere, your volume group needs to have some free space.

Output of vgs on one of my systems:
<pre>vgs
  VG        #PV #LV #SN Attr   VSize  VFree
  VG_System   1   4   0 wz--n- 14,90g 4,56g</pre>

This example shows that the volume group VG_System is 14,90G large and has 4,56G free space. Within this free space, a snapshot can be created. The snapshot size depends on how much data you expect to change while the snapshot exists. A 2G snapshot will be lost, if more than 2G data is changed on the snapshoted volume. For a normal system backup 2G is probably enough. The script will backup the volumes in order not simultaneously, which means for five volumes in a volume group you need only 1x2G, not 5x2G for snapshotting.

## SSH
The backups are stored on a remote server, which must be reachable via ssh. Unless you wan't to type a password while every backup you do, it is advised to setup ssh public key authentication. Also you shoubld create a dedicated backup user on your remote server. If everything is up and running, create a connection to your backup server and accept the ssh fingerprint. This has to be done only once.

## Output
Default, the script will only write errors and "Backup successful!" at the end of a backup to stdout. If you need a more verbose output, you need to turn on verbose logging by setting 'VERBOSE=1' in the config file. The verbose output also goes to stdout.

## Nagios Plugin
You can monitore the success of backups via nagios. Look at the usage of the plugin, to get further informations.