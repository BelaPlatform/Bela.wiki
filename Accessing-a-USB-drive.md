To access data on a USB drive connected to Bela, the usual Linux way will work. Here are step-by-step instructions. You will need to access the board's filesystem through an `ssh` client in order to edit some of the files on the board. 

**Warning**: if you corrupt the file `/etc/fstab`, and you are running a version of the Bela image <= v0.3.6b, then the board may stop showing up as a network interface. Make sure you have an alternative means to access the board, and/or backup your project files before you start the process below.

So, here we go:

- bring up a terminal emulator and `ssh` onto the  board: `ssh root@192.168.7.2` or `ssh root@192.168.6.2`, depending on your OS and the version of the board you are running. See [here](https://github.com/BelaPlatform/Bela/wiki/The-IP-address%28es%29-of-Bela) for more details
- find out in `/dev/` where your USB drive is. Running `ls /dev` before and after plugging the USB and looking at the diff between the two should help, e.g.:
```
$ ls /dev > without # run this without the USB drive
$ ls /dev > with # run this with the USB drive
$ diff without with
5a6
> bsg
82a84,86
> sda
> sda1
> sg0
```
In my case `/dev/sda` is the device, and `/dev/sda1` is the first (and only) partition. It also shows up in `/dev/disk/by-id/usb-VendorCo_ProductCode_9207045B73296734835-0\:0-part1`. You can use either, the former will be more generic and work for any USB drive that shows up as `/dev/sda1`; the latter will be more specific and bound to the exact USB drive you have plugged in. Depending on your needs, you may decide to use one or the other. In the instructions that follow, I use `/dev/sda1` for the device and `/mnt/usb` as the mount point. Feel free to amend them according to your specific case.

- mount it manually and make sure it works:
```
mkdir -p /mnt/usb
mount /dev/sda1 /mnt/usb
ls /mnt/usb
```
this should show you the files on the USB drives

- save the configuration so that it mounts automatically, on boot or on hotplug: edit `/etc/fstab` and add the following line
```
/dev/sda1 /mnt/usb vfat defaults,nofail 0 2
```
the explanation for the fields, and more options are available by typing `man fstab` on the board (or [here](https://linux.die.net/man/5/fstab)).

- make sure everything is fine with `/etc/fstab`: corrupting that file may cause problems at reboot. Some tests you could do:
```
umount /mnt/usb
mount /mnt/usb # this is shorter than previously, because the remaining information is picked from /etc/fstab
ls /mnt/usb
```
note that at this point plugging/unplugging the USB drive will **not** automount it yet (it requires a reboot).

- if all works fine, do a graceful `reboot`. Upon reboot, the USB drive should automatically mount to `/mnt/usb`, either at boot, or any time you plug it in. Remember that in order to avoid data corruption it is always recommended to run `umount /mnt/usb` before hot-unplugging (or just gracefully shutdown the system, and the OS will take care of that for you).