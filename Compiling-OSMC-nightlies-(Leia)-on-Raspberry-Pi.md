Install latest stable OSMC from https://osmc.tv/download/

`sudo apt-get install make git`

`git clone http://github.com/Stormtrooper/osmc -b gmc-18`

`sudo nano /etc/apt/sources.list`

Add:

deb http://apt.osmc.tv jessie-devel main

`sudo apt-get update`

`sudo apt-get dist-upgrade`

**Building rbp2 Image**

`cd osmc/package/mediacenter-next-osmc/`

`make rbp2`

Build will fail complaining about FMT Missing. You will need to build FMT:

`sudo chroot /opt/osmc-tc/armv7-toolchain-osmc/`

`cd /mnt/package/mediacenter-next-osmc/src/xbmc-xxxxxx`

`make -C tools/depends/target/libfmt PREFIX=/usr/local`

`apt-get install swig3.0`

`cp /usr/lib/jvm/java-7-openjdk-armhf/jre/lib/arm/jli/libjli.so /usr/lib/libjli.so`

`git config user.name "John Doe"`

`git config user.email "johndoe@example.com"`

`exit`

`make rbp2`

**Building rbp1 Image**

`cd osmc/package/mediacenter-next-osmc/`

`make rbp1`

Build will fail complaining about FMT Missing. You will need to build FMT:

`sudo chroot /opt/osmc-tc/armv6l-toolchain-osmc/`

`cd /mnt/package/mediacenter-next-osmc/src/xbmc-xxxxxx`

`make -C tools/depends/target/libfmt PREFIX=/usr/local`

`apt-get install swig3.0`

`cp /usr/lib/jvm/java-7-openjdk-armhf/jre/lib/arm/jli/libjli.so /usr/lib/libjli.so`

`git config user.name "John Doe"`

`git config user.email "johndoe@example.com"`

`exit`

`make rbp1`