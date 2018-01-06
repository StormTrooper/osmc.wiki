For the latest nightlies you will first need to upgrade to stretch:

https://discourse.osmc.tv/t/testing-osmc-images-for-debian-stretch/55016

Once upgraded then install dependencies for building:

`sudo apt-get install make git`

Clone git:

`git clone http://github.com/Stormtrooper/osmc -b gmc-18`

Update source list. Edit

`sudo nano /etc/apt/sources.list`

And add:

> deb http://apt.osmc.tv stretch-devel main

Then run update:

`sudo apt-get update`

`sudo apt-get dist-upgrade`

**Building rbp2/Vero2/Vero3 Image**

`cd osmc/package/mediacenter-next-osmc/`

`make rbp2`
(Or make vero2, make vero3)

Build will fail complaining about FMT Missing. You will need to build FMT (This is only required once off, or or when toolchain is purged)

`sudo chroot /opt/osmc-tc/armv7-toolchain-osmc/`

`cd /mnt/package/mediacenter-next-osmc/src/xbmc-xxxxxx`
(Where xxx is the commit version)

`make -C tools/depends/target/libfmt PREFIX=/usr/local`

The following steps also need to be performed otherwise the builds will fail:

`cp /usr/lib/jvm/java-8-openjdk-armhf/jre/lib/arm/jli/libjli.so /usr/lib/libjli.so`

`git config --global user.name "John Doe"`

`git config --global user.email "johndoe@example.com"`

`exit`

Then try rebuilding:

`make rbp2`

**Building rbp1 Image**

`cd osmc/package/mediacenter-next-osmc/`

`make rbp1`

Build will fail complaining about FMT Missing. You will need to build FMT (This is only required once off, or or when toolchain is purged)

`sudo chroot /opt/osmc-tc/armv6l-toolchain-osmc/`

`cd /mnt/package/mediacenter-next-osmc/src/xbmc-xxxxxx`
(Where xxx is the commit version)

`make -C tools/depends/target/libfmt PREFIX=/usr/local`

The following steps also need to be performed otherwise the builds will fail:

`cp /usr/lib/jvm/java-8-openjdk-armhf/jre/lib/arm/jli/libjli.so /usr/lib/libjli.so`

`git config --global user.name "John Doe"`

`git config --global user.email "johndoe@example.com"`

`exit`

Then try rebuilding:

`make rbp1`