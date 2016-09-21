- [Welcome to FreeBSD Desktop](#welcome-to-freebsd-desktop)
    + [Providing better kernel support for desktop users](#providing-better-kernel-support-for-desktop-users)
    + [Building Kernel From Scratch](#building-kernel-from-scratch)
    + [Installing Required Userland Components](#installing-required-userland-components)
      - [Using Binary Packages](#using-binary-packages)
      - [Building From Source](#building-from-source)
    + [Triaging Panics](#triaging-panics)
    + [Testing i915kms Driver Using a Pre-Built Image](#testing-i915kms-driver-using-a-pre-built-image)
    + [Reporting Problems](#reporting-problems)
    + [Common configuration issues:](#common-configuration-issues-)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents courtesy of markdown-toc</a></i></small>

# Welcome to FreeBSD Desktop
### Providing better kernel support for desktop users

This wiki will walk you through enabling newer Intel i915 based GPU's on FreeBSD.  This code is currently a fork of FreeBSD-CURRENT and has brought Linux KBI compatibility inline with the current Linux-4.7 Kernel.  Support for Haswell and newer Intel supports is working, and bug reports and testing are highly encouraged.

### Building Kernel From Scratch

To run the code in this repository you will need to ensure that your system is tracking FreeBSD-CURRENT.  The best way to ensure your system is compatible is to clone [this](git@github.com:FreeBSDDesktop/freebsd-base-graphics.git) repository and then build/install the FreeBSD "world" locally.

First, you will need to clone the drm-next-4.7 branch from the freebsd-base-graphics repo.  _N.B. the drm-next branch tracks upstream but is not guaranteed to work at any point in time, as such Intel GPU users should track the drm-next-4.7 branch_:

`    git clone https://github.com/FreeBSDDesktop/freebsd-base-graphics.git -b drm-next-4.7`

Then, if this is the first time you are running code from this repository, you will need to build/install the FreeBSD world.  The best guide to doing this is here: [https://www.freebsd.org/doc/handbook/makeworld.html](https://www.freebsd.org/doc/handbook/makeworld.html).

Once you have a userland and kernel that are in sync from this repository you can test out new commits by simply building the new kernel like so:

```
export MAKEOBJDIRPREFIX=<path to build directory>
make -j<ncpus> buildkernel -s
su; make -j10 installkernel -s; shutdown -r now
```

**NB:** Note that driver support requires changes to sys which have yet to be committed and thus will not work with a stock kernel from HEAD.

***

### Installing Required Userland Components


The 2.21.15 xf86-video-intel from ports dates back to Haswell and will not support full acceleration on Broadwell and Skylake processors.

On newer hardware you will want to install a newer ddx and Xorg. You have two options to fulfill these requirements, prebuilt binary packages or locally build packages from source.  

#### Using Binary Packages

There is a pkg repository available at the following co-ordinates, which has prebuild binaries of the Xorg code that is suitable for the drm-next branch:

```
FreeBSD-ports: {
  url: "http://www.bsddesktop.com/images/120amd64-ports-graphics-xserver-mesa-next/"
  enabled: yes
}
```

Place this configuration file at the following location:

`/usr/local/etc/pkg/repos/FreeBSD-ports.conf`

Then you could install the required packages as well as the XFCE4 desktop environment by executing the following command:

```
$ pkg install -r FreeBSD-ports xorg xf86-video-intel xfce
```

This should install all of the needed Xorg and XFCE packages as well as the updated Intel driver for Xorg, allowing you to use the new i915kms kernel driver.  It is highly recommended that you install packages using the "-r FreeBSD-ports" switch as this will ensure you are installing the correct binaries.

#### Building From Source

Alternatively you can build from source using the code in the xserver-next branch located in the freebsd ports graphics repo here:

`git clone https://github.com/freebsd/freebsd-ports-graphics -b xserver-next`

You will need to build xorg-server and all the corresponding dependencies. The xorg-server ABI has changed so all xf86-* ports need to be rebuilt.

It's probably easiest using poudriere to build packages from these once and then install them on all of your systems. The use of poudriere is beyond the scope of a wiki for graphics drivers.  Having said that, configuring poudriere like so should enable you to build against the appropriate branch:

1) set "GIT_URL=git://github.com/freebsd/freebsd-ports-graphics" in poudriere.conf

2) issue this poudriere command to checkout the appropriate branch: "poudriere ports -c -m git -B xserver-next -p xserver-next"


***

### Triaging Panics

The version of GDB in FreeBSD's src tree dates back to 2004. 6.1.1 was the last release before GDB switched to GPLv3. Consequently, by default everything in the src tree is built with DWARF2 - which is a rather lossy debug format in the presence of any optimization. To improve the situation somewhat one can install gdb from ports (just "pkg install gdb") and change the build defaults:

```
diff --git a/sys/conf/kern.mk b/sys/conf/kern.mk
index f561f8a..5349b37 100644
--- a/sys/conf/kern.mk
+++ b/sys/conf/kern.mk
@@ -198,7 +198,7 @@ CFLAGS+=    -fstack-protector
 # but critical for these newer versions.
 #
 .if ${CFLAGS:M-g} != "" && ${CFLAGS:M-gdwarf*} == ""
-CFLAGS+=       -gdwarf-2
+CFLAGS+=       -gdwarf-4 -ggdb3
 .endif
 
 CFLAGS+= ${CWARNFLAGS} ${CWARNFLAGS.${.IMPSRC:T}}
```
One can invoke the kgdb from ports as follows:

`kgdb711 /boot/kernel/kernel /var/crash/vmcore.last`


***


### Testing i915kms Driver Using a Pre-Built Image
As of now a majority of the work being done for FreeBSDDesktop is to bring the linuxkbi compatibility layer in sync with more recent Linux kernels (currently 4.4.6).  The i915kms graphics driver is being used to push this effort.  Matt Macy has made disk images available that are suitable for testing this work at the following URL:

[http://www.bsddesktop.com/images/](http://www.bsddesktop.com/images/)

To make use of this image you need to do the following:

1. Download latest cftdisk image and uncompress it.
2. "dd" the disk image to a USB drive that is at least 16GB in size like so:

    `$ dd if=/path/to/cftdisk.img of=/dev/da0 bs=1m` 

3. Boot the disk image.  You can login as root (with no password) or as joeuser with "joeuser" as default password.
4. If i915kms module has not loaded you can load it like so:

    ` # kldload i915kms`

At this point you should now have a system with i915 KMS and DRI2 kernel modules loaded.  You can now test Xorg using the latest Intel graphics driver.  Use the latest xf86-video-intel driver at the following URL since the version in ports is quite out of date currently:

[http://www.bsddesktop.com/images/xf86-video-intel-2.99.917.20160417.txz](http://www.bsddesktop.com/images/xf86-video-intel-2.99.917.20160417.txz)

Install the driver like so:

`# pkg install -f ./xf86-video-intel-2.99.917.20160417.txz`

Finally, if you are testing the latest CFT image there should be a file named "/etc/X11/xorg.conf.d/20-intel.conf" which is suitable for testing.  If you are installing this on your local disk you can enable the Intel driver like so:

    Section "Device"
         Option     "AccelMethod"                "sna"
         Identifier  "Card0"
         Driver      "intel"
    EndSection

At this point you should be able to test Xorg by running "startx" from the console.


***

### Reporting Problems

1. First make sure you check the section bellow titled `Common configuration issues` to make sure you have configurd your environment correctly.

2. Check for pre-existing issues that match you problem here: [Issues](https://github.com/FreeBSDDesktop/freebsd-base-graphics/issues)

3. If you do not see an existing issue please provide a **descriptive** but report via this repos [Issues] (https://github.com/FreeBSDDesktop/freebsd-base-graphics/issues) portal.
    * Ensure you provide the output of `uname -a` as well as your hardware architecture via the output of `sysctl hw.model`

4. Attach any pertinent backtraces or log files as documented above in the "Triaging Panics" section.


***

### Common configuration issues:

1. Ensure the user launching Xorg is a member of the `video` group, otherwise you will not have access to /dev/drm/ 
devices.

2. This sysctl knob will increase the likelihood that you can capture a kernel panic.  This is because reliably transitioning to ddb in a panic caused by a driver bug is not something one can count on:

    `debug.debugger_on_panic=0`


3. This should also help you catch a core for analysis as well.  Set the following in /boot/loader.conf

    `dev.drm.skip_ddb="1"`

4. The following can be useful for providing context and can be set in loader.conf to ensure debug output remains enabled  The one problem with it is that debug output will slow things down enough to mask many problems.:

    `dev.drm.drm_debug_persist=1`

5. This can be changed at run-time. -1 is equivalent to setting all the debug flags.

    `dev.drm.drm_debug=-1`


6. set vblank_mode=0 when testing glxgears like so:

    `$ export vblank_mode=0 && glxgears`

