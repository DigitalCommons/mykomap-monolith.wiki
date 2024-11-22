A page for administration notes.

# In case of server problems

## Hetzner Cloud.

First port of call is probably Hetzner. The login should be in our password store service. Then you need to navigate to Hezner's Cloud services (Their Robot site is for bare metal.)

Check the graphs to see if the server is under heavy load CPU/IO/Network, has a full disk, has stopped, or is otherwise having problems. There is a dropdown which can switch the view from "Live" to an overview of the last hour, day, month, etc.

- List of DCC servers: https://console.hetzner.cloud/projects/1450952/servers
  - Prod-2 graphs: https://console.hetzner.cloud/projects/1450952/servers/39640291/graphs
  - Dev-2 graphs: https://console.hetzner.cloud/projects/1450952/servers/36089475/graphs

If it's a load issue, there's a "Rescale" tab with which we can upgrade the server to more CPU, Memory and disk space. This should be quick, but it will require a reboot.

If it's something which has run amok on the server, it *may* be resolved need a reboot. Use the reset button on the "Power" tab.

However, not if the disks are full, and this can't be determined from the Hetzner console directly.

Some clues might be available from the server console, which you can open using the link in the "Actions" dropdown for the server on the graph page above. This is like taking a peep at the physical monitor of the server, if it had one.   If things are looking normal you'll just see a log-in prompt. But you might find some system log messages there which give you a clue.


## Root console things

At the time of writing, there is no password access to the root (or in fact any) user accounts on the server, so you can't actually log in via the server console. But you can reset the root password on the "Rescue" tab of the Hetzner console, although this will probably trigger a reboot.  However, then you can use that to log into the server console.

Alternatively someone with access can add your SSH public key, if you have one, to `/root/.ssh/authorized_keys`, and then you should be able to ssh in via `root@prod-2.digitalcommons.coop` (insert correct hostname as appropriate)

However, when the server is in real trouble, perhaps because it can't cope with the load, typically logging on the console is fraught with problems.  In which case using the Hetzner console is better.


### Disk full?

You can check the disk's capacity and free space with `df -h`. At the time of writing, the output looks like this:

```
root@dev-2:~# df -h
Filesystem      Size  Used Avail Use% Mounted on
tmpfs           775M  936K  774M   1% /run
/dev/sda1        75G   53G   20G  74% /
tmpfs           3.8G     0  3.8G   0% /dev/shm
tmpfs           5.0M     0  5.0M   0% /run/lock
/dev/sda15      253M  6.1M  246M   3% /boot/efi
tmpfs           775M     0  775M   0% /run/user/0
tmpfs           775M     0  775M   0% /run/user/7001
tmpfs           775M     0  775M   0% /run/user/7003
tmpfs           775M     0  775M   0% /run/user/7002
```

This tells us that the main disk `/` is 75% full, with 20G available.  The other partitions can mostly be ignored. 

If it's near 100% then the server is in trouble. Fixing that requires either increasing the disk size or finding some garbage or otherwise deletable files to remove.  If your technical skill is low, using the "Rescale" option mentioned in the section above is probably the safest option.  However, typical places to look are in `/var/` - safe things to delete will be in directories named `tmp` `temp` `cache` or similar. Avoid deleting logs unless you really have to, but that's another thing which can fill up.  E.g.

```
root@dev-2:~# du -sh /var/*
2.6M    /var/backups
121M    /var/cache
4.0K    /var/crash
40G     /var/lib
4.0K    /var/local
0       /var/lock
4.5G    /var/log
4.0K    /var/mail
4.0K    /var/opt
0       /var/run
28K     /var/spool
14M     /var/tmp
112M    /var/www
root@dev-2:~# du -sh /var/tmp.*
du: cannot access '/var/tmp.*': No such file or directory
root@dev-2:~# du -sh /var/tmp/*
4.0K    /var/tmp/cloud-init
8.0K    /var/tmp/systemd-private-5d313365530846358c648b6ed26b16fd-apache2.service-k3rsZh
8.0K    /var/tmp/systemd-private-5d313365530846358c648b6ed26b16fd-systemd-logind.service-nMa2no
8.0K    /var/tmp/systemd-private-5d313365530846358c648b6ed26b16fd-systemd-resolved.service-bGGS1b
8.0K    /var/tmp/systemd-private-5d313365530846358c648b6ed26b16fd-systemd-timesyncd.service-jAqmK6
14M     /var/tmp/virtuoso
root@dev-2:~# du -sh /var/log/*
4.0K    /var/log/alternatives.log
12K     /var/log/alternatives.log.1
4.0K    /var/log/alternatives.log.10.gz
4.0K    /var/log/alternatives.log.11.gz
4.0K    /var/log/alternatives.log.12.gz
4.0K    /var/log/alternatives.log.2.gz
4.0K    /var/log/alternatives.log.3.gz
[...elided]
```

If you're really hunting for the culprit, you can get a sorted list of directories and files by size using:

```
root@dev-2:~# du -cax / | sort -rn | tee filesizes.txt | head
55008892        total
55008892        /
46799932        /var
41895664        /var/lib
33852844        /var/lib/mysql
32256420        /var/lib/mysql/property_boundaries
18362384        /var/lib/mysql/property_boundaries/land_ownership_polygons.ibd
11341836        /var/lib/mysql/property_boundaries/pending_inspire_polygons.ibd
7584452 /var/lib/backups
7584448 /var/lib/backups/property_boundaries.borg
```

This also writes the list to `filesizes.txt` which you can inspect with `less filesizes.txt` (press the 'h' key after running it for help, or run `man less` for the manual page)

## Rebooting from the root console

You can do that like this:

```
root@dev-2:~# reboot
```

There's also a `halt` command, but the server will stay off if you use that.

## Monitoring and restarting the mykomap server

... to be written.
