# Welcome to FreeBSD Desktop
### Providing better kernel support for desktop users

### Background
This wiki will walk you through enabling newer Intel i915 based GPU's on FreeBSD.  This code is currently a fork of FreeBSD-CURRENT and has brought Linux KBI compatibility inline with the current Linux-4.7 Kernel.  Support for Haswell and newer Intel supports is working, and bug reports and testing are highly encouraged.

There are multiple branches in this repository under active development.  While the drm-next branch tracks upstream, it is not guaranteed to work at any point in time, as such Intel GPU users should track the _drm-next_ branch.  This guide covers getting the source-code and building it on your system.

Once your system is able to load the updated i915kms.ko you will need an updated Xorg server and set of drivers.  This guide also explains configuring your local system to install these updated packages, or build them yourself locally.

***

### Building Kernel From Scratch

The drm-next branch contains updates to support Linux-4.7 Kernel ABI calls, and as such allows us to import the latest Intel supplied Linux graphics drivers.  To make this happen you'll need to build and install an updated kernel as well as world.

First, you will need to clone the drm-next branch from the freebsd-base-graphics [repo](https://github.com/FreeBSDDesktop/freebsd-base-graphics) like so:  

`    git clone https://github.com/FreeBSDDesktop/freebsd-base-graphics.git -b drm-next`


You can follow the instructions in the Handbook located [here](https://www.freebsd.org/doc/handbook/makeworld.html) for building and installing your new world and kernel.  A brief example may look like:

```
pkg install llvm40
cd <path to drm-next checkout>
make -j<ncpus> buildworld -s
make -j<ncpus> buildkernel -s
sudo make -j<ncpus> installkernel -s
sudo mergemaster -p -m <path to drm-next checkout>
sudo make installworld -s
sudo mergemaster -m <path to drm-next checkout>
```

***

### Loading Kernel Module

After building and installing the kernel from the drm-next repository the module can be loaded in multiple ways.  After X has been installed you can run "starx" and Xorg will take care of loading the i915kms.ko.  Alternatively you can append the following to rc.conf:

```
kld_list="i915kms"
```
It is also possible to load the module via /boot/loader.conf this is necessary, and is most likely slower than the methods mentioned above.

Another critical step is to add your local user to the video group, this will allow your user to access the critical /dev/drm devices for X to operate.

***

### Installing Required Userland Components


The 2.21.15 xf86-video-intel from ports dates back to Haswell and will not support full acceleration on Broadwell and Skylake processors.

On newer hardware you will want to install a newer ddx and Xorg. You have two options to fulfill these requirements, prebuilt binary packages or locally build packages from source.

#### Using Binary Packages

There is a pkg repository available at the following co-ordinates which has prebuilt binaries of the Xorg code that is suitable for the drm-next-4.7 branch:

```
FreeBSD-ports: {
  url: "http://www.bsddesktop.com/images/120amd64-ports-graphics-xserver-mesa-next/"
  enabled: yes
}
```

Disable the existing pkg repository located in /etc/pkg/FreeBSD.conf and place the above snippet here:

`/usr/local/etc/pkg/repos/FreeBSD-ports.conf`

Next you could install XFCE4, for example, by executing the following command:

```
$ pkg install -r FreeBSD-ports xorg xf86-video-intel xfce
```

This should install all of the needed Xorg and XFCE packages as well as the updated Intel driver for Xorg, allowing you to use the new i915kms kernel driver.

#### Building From Source

Alternatively you can build from source using the code in the xserver-next branch located in the freebsd ports graphics repo here:

`git clone https://github.com/freebsd/freebsd-ports-graphics -b xserver-next`

Just a quick note For Dell Latitude E7270 master worked with "mate and slim":

`git clone https://github.com/freebsd/freebsd-ports-graphics -b master`

Then 

`cd freebsd-ports-graphics/x11/xorg/ && make config`

Select keyboard mouse and intel driver only and:

`make deinstall && make install clean`

Afterwards descend to "mate":

`cd ../mate && make deinstall && make install clean`

Install slim from packages: 

`pkg install slim`

Add to "rc.conf":

`dbus_enable="YES"`
`hald_enable="YES"`
`moused_enable="YES"`
`slim_enable="YES"`

Add to user .xinitrc and reboot:

`echo "exec mate-session" >> ~/.xinitrc`

You will need to build xorg-server and all the corresponding dependencies. The xorg-server ABI has changed so all xf86-* ports need to be rebuilt.

It's probably easiest using poudriere to build packages from these once and then install them on all of your systems. The use of poudriere is beyond the scope of a wiki for graphics drivers.  Having said that, configuring poudriere like so should enable you to build against the appropriate branch:

1) set "GIT_URL=git://github.com/freebsd/freebsd-ports-graphics" in poudriere.conf

2) issue this poudriere command to checkout the appropriate branch: "poudriere ports -c -m git -B xserver-next -p xserver-next"
