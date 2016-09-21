## Testing and Debugging Tips
First - read the main [wiki](https://github.com/FreeBSDDesktop/freebsd-base-graphics/wiki).

After you have successfully gotten your system up and running using the code in the drm-next-4.7 branch it will certainly be helpful to test and assist in any debugging any problems that arise.  Here is some useful information to help with this process.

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
