### Keyboard input is slow...
Frame buffer compression does not work well on all hardware. It can be disabled by setting
`compat.linuxkpi.enable_fbc=0` 

If that doesn't work, try switching to UXA. If keyboard input is still slow after making those two changes open an issue.

### Glxgears only reports 20 frames!
If it's not doing software rendering (i.e. you haven't added yourself to the video group), you need to disable synchronization with screen refresh. You can usually do it as follows:

% vblank_mode=0 glxgears

### I see artifacts, how do I fix?
On many systems this has yet to be resolved. However, when it's stable usually SNA will reduce / eliminate any artifacts seen with UXA.

### X hangs on my Skylake at startup.
Known issue. I'm not sure what the underlying problem is yet. UXA works very well.

### I have terrible artifacts on my Haswell.
If you're using UXA this is a known issue. Use SNA it works very well for almost everyone.

### How can I help?
Test as many different workloads as you can on as many different systems as you can. If you're feeling ambitious, you can do more targeted regression testing of the driver by getting the intel gpu tools to build on FreeBSD. See the following [mailing list post](https://lists.x.org/archives/xorg-announce/2016-March/002679.html).

