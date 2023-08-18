This tutorial has the purpose to install Debian with BTRFS file system, automatic subvolumes and Snapper rollout.

As you know Debian Live use Calamares for install and every program must have config somewhere :)

So, start booting with usb live, I've used Gnome Edition and stop to start installation, first we must open terminal: 

`sudo -i`

`nano /etc/calamares/modules/mount.conf`

and past at the end of the file: 

![immagine](https://github.com/robertocannito/debian/assets/107928595/78706d85-19a7-4d71-a2c6-35a45a14be8c)


you may change add or delete subvolumes that you need

After that you may start standard installation with BTRFS file system as usual, at the end restart BUT THERE'S A TRICK

Debian use in fstab incorrect variation and system stop to work correctly, you must restart again with Debian Live and arrange same change in fstab:

boot again with live and open terminal:

`sudo -i`

you must mount your root disk in mnt, if you don't know the disk id, open app Disk and check there if is sda2 or other 

`mount /dev/sda2 /mnt`

`cd /mnt`

`cd @ `

there you will find etc and then fstab

`cd etc`

`nano fstab`

my fstab is:

UUID=47d34a4f-b1f9-4540-9f2d-a2aa563c41e5 / btrfs subvol=/@,defaults,noatime,space_cache=v2,compress=zstd,discard 0 0

UUID=47d34a4f-b1f9-4540-9f2d-a2aa563c41e5 /root btrfs subvol=/@root,defaults,noatime,space_cache=v2,compress=zstd,discard 0 0

UUID=47d34a4f-b1f9-4540-9f2d-a2aa563c41e5 /srv btrfs subvol=/@srv,defaults,noatime,space_cache=v2,compress=zstd,discard 0 0

UUID=47d34a4f-b1f9-4540-9f2d-a2aa563c41e5 /var/cache btrfs subvol=/@cache,defaults,noatime,space_cache=v2,compress=zstd,discard 0 0

UUID=47d34a4f-b1f9-4540-9f2d-a2aa563c41e5 /var/log btrfs subvol=/@log,defaults,noatime,space_cache=v2,compress=zstd,discard 0 0

UUID=47d34a4f-b1f9-4540-9f2d-a2aa563c41e5 /var/tmp btrfs subvol=/@tmp,defaults,noatime,space_cache=v2,compress=zstd,discard 0 0

UUID=47d34a4f-b1f9-4540-9f2d-a2aa563c41e5 /var/lib/AccountsService btrfs subvol=/@var@lib@AccountsService,defaults,noatime,space_cache=v2,compress=zstd,discard 0 0

UUID=47d34a4f-b1f9-4540-9f2d-a2aa563c41e5 /var/lib/gdm3 btrfs subvol=/@var@lib@gdm3,defaults,noatime,space_cache=v2,compress=zstd,discard 0 0

UUID=47d34a4f-b1f9-4540-9f2d-a2aa563c41e5 /.snapshots btrfs subvol=/@snapshots,defaults,noatime,space_cache=v2,compress=zstd,discard 0 0

UUID=5ad96b47-98e1-410b-a7ca-6246c9d43d81 /home btrfs defaults,noatime,space_cache=v2,compress=zstd,discard 0 0 `

 The trick part is to change all is over noatime with the up above, save fstab and restart normally.

This is the fist step, to have a correct file system in btrfs with correct subvolumes

As you may see my /home is in normal partition and not in subvolume, this is a problem for Calameres because I have 2 disks and home is in second disk and Calamares doesn't recognize this, on my other laptop with only 1 hard disk all has gone well.


**### SNAPPER**

We will install Snapper and the required packages to set GRUB-BTRFS with: 

`sudo apt install snapper inotify-tools git make`

We need to make some prep-work to set snapper to save our snapshots to the subvolume snapshots that we created previously. 

` cd /`

`sudo umount .snapshots`

`sudo rm -r .snapshots `

At this point we can create a new configuration for Snapper: 

`sudo snapper -c root create-config /`

 The new configuration should have created a new “.snapshots” directory and as well a new BTRFS subvolume of the same name.

We will remove this new subvolume and link our own created snapshots subvolume to this path, so our snapshots will be safely stored in a different location.

To remove the auto-created subvolume use: 

`sudo btrfs subvolume delete /.snapshots`

Let’s re-create the directory: 

`sudo mkdir /.snapshots`

Now we can re-mount our subvolume snapshots to “/.snapshots” with: 

`sudo mount -av`

Disabling auto-snapshot on boot: 

`sudo systemctl disable snapper-boot.timer`

Disabling the Snapper timeline: 

`sudo snapper -c root set-config 'TIMELINE_CREATE=no'`

Add the “sudo” group to allow our user to use snapper: 

`sudo snapper -c root set-config 'ALLOW_GROUPS=sudo`

`sudo snapper -c root set-config 'SYNC_ACL=yes' `

I will keep only 30 pairs of snapshots, you can set a different number if you desire, use the command to set this limit: 

`sudo snapper -c root set-config "NUMBER_LIMIT=30"`

`sudo snapper -c root set-config "NUMBER_LIMIT_IMPORTANT=30" `


**### GRUB-BTRFS**

GRUB-BTRFS is not available on the Debian repos so we are going to install from source, let’s clone the repo and install it: 

`git clone https://github.com/Antynea/grub-btrfs.git`

`cd grub-btrfs`

`sudo make install `

 The installation should be successful and if it is it should also already detect our created snapshot.

Now we must enable the monitoring service so that GRUB-BTRFS can automatically update every time we create or delete a snapshot and update our grub menu with:

To start the daemon run:

`sudo systemctl start grub-btrfsd`

To activate it during system startup, run:

`sudo systemctl enable grub-btrfsd `


**### Snapper-Rollback**

Also needs to be installed from Git:

cd ..

if you were inside the previous git repo

`git clone https://github.com/jrabinow/snapper-rollback.git`

`cd snapper-rollback`

`sudo cp snapper-rollback.py /usr/local/bin/snapper-rollback`

`sudo cp snapper-rollback.conf /etc/`

`sudo nano /etc/snapper-rollback.conf`

Since we are using Debian, the main subvolume will be named rootfs instead of @. Thus, it's necessary to edit that line to make it look like this:

config for btrfs root

[root]

Name of your linux root subvolume

subvol_main = @rootfs

That is all, I've tested on my two notebook and I hope this will help you in this matter.

Additional tools:

If you want you may also install btrfs-assistant, this is an easy tools for snapshots management, very nice to use:

`https://gitlab.com/btrfs-assistant/btrfs-assistant`


Another tools also good for description in snapper is

`https://gist.github.com/imthenachoman/f722f6d08dfb404fed2a3b2d83263118`

in debian snapper has not description, just one pre and one post apt, with this script you will have a full descption:



![Schermata del 2023-08-18 15-56-04](https://github.com/robertocannito/debian/assets/107928595/745be2aa-5d42-4e31-9ba4-d452b2afd1cf)

