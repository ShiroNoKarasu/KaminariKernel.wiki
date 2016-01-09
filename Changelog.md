**1.3:**
* Built from scratch
* Compiled using Linaro 5.2 toolchain
* All hotplugging drivers except Bricked were removed
* Additional governors: Bioshock, Dancedance, Darkness, Impulse, Intelliactive, Lionheart, Smartmax, Yankactive, Yankdemand
* Removed: Intellithermal
* Kept: FauxSound, Kcal, DT2W, USB Fast Charge, and others
* Fixed (finished) GPE+F2FS / Stock+Ext4 support
* Fixed I/O scheduler override on stock ROMs
* Fixed init.d support
* SELinux set back to Permissive

**1.2.3:**
* Reverted to Linaro 4.9.4 toolchain
* Removed CPU-Boost
* Removed Powersuspend
* Default governor changed to Interactive
* State Notifier updates
* Miscellaneous changes

**1.2.2 Revision 1:**
* Fixed a potential issue with ADB on the latest TWRP release

**1.2.2:**
* SELinux set back to Enforcing
* Disabled AutoSMP hotplug
* Re-enabled MSM Hotplug

**1.2.1:**
* Switched to XZ compression
* Reverted some unneeded defconfig changes
* Alucard, DanceDance, Darkness, Hyper, Ondemandplus & Pegasusq governors say goodbye
* Mako & MSM hotplugs also say goodbye
* Init.Kaminari.sh has been cleaned up
* Wakeup boost disabled by default
* Zram size changed back to 250MB
* Minimum cpu frequency set to 249MHz
* Chainfire's modified adbd binary removed (I suggest you use the adbd insecure app)
* Forced noatime and nodiratime mount options to decrease write activity (and consequently flash memory wear)

**1.2:**
* Built using Ubuntu 15.10
* Built using a custom Linaro 5.2 toolchain optimized for Cortex-A7 processors

**1.2 Alpha 3:**
* Nightmare governor says _Auf Wiedersehen_ (Was causing kernel panics)
* Wheatley governor is gone too
* Added AutoSMP hotplug from hurtsky's kernel
* Impulse governor set as default and tweaked using values from optimus kernel[/hide]

**1.2 Alpha 2:**
* Built with new Linaro 5.2 toolchain
* Merged CM changes
* Powersuspend ~~gloriously~~ returns
* Alucard and Dancedance governors are back
* Yankactive should be enabled now
* Added Darkness, Hyper, Nightmare & Ondemandplus governors
* Some other changes

**1.2 Alpha 1:**
* Built from scratch
* No more version bumps - this one will stay at 3.4.42 (Actually these version bumps do more harm than good)
* New hotplug thread infrastructure (Thanks Flashhhh / @desaishivam26 & @hurtsky)
* Intelliplug is (kinda) gone - Intelli Hotplug "replaces" it
* Alucard Hotplug is gone
* Added Wheatley governor
* CAF CPU-Boost changes (Thanks Flashhhh)
* Merged some CM fixes
* Some more stuff

**1.1.3 Alpha 1:**
* Alucard, Mako and Intelliplug say goodbye
* Powersuspend says goodbye too
* No more CPU overclocking (Just a placebo effect btw)
* LMK tweaks
* Enabled Adaptive LMK
* Updated Impulse and MSM Hotplug

**1.1.2 Revision 1:**
* Dt2w disabled by default (but it's still present)
* Changed zram size to 400MB

**1.1.2:**
* DanceDance and Alucard governors say goodbye

**1.1.1:**
* Switched to LZO compression (de nuevo)
* Added Alucard and Impulse cpu govs
* Slimbus overclocked a bit
* Flashlight a lil bit more powerful

**1.1:**
* Moved out of the alpha stage since it's stable enough
* Brought back Alucard, Mako, and Msm Hotplugs

**1.1 Alpha 4:**
* Reverted to Linaro toolchain
* Increased CPU voltages
* Decreased RAM frequency

**1.1 Alpha 3:**
* Built with SaberMod 6.0 toolchain
* Fixed USB OTG and Kexec Hardboot

**1.1 Alpha 2:**
* Built with -O3 flag. XZ compression will stay
* Brought back msm hotplug & intelliplug (Thanks to flashhhh for intelli & thanks to hurtsky for msm)
* Brought back intelliactive & intellidemand governors
* Brought back bfq & tripndroid i/o schedulers
* Added optimized SHA algorithms (Thanks to hurtsky - I've taken them from his kernel)

**1.1 Alpha 1:**
* Built from a new branch
* Almost every feature from the 1.0.x versions is present
* Asynchronous Fsync says goodbye (Apparently it was just a placebo)
* Reverted almost all of hurtsky's changes
* Built with -O2 flag and XZ compression
* More stuff will be added later

**1.0.10:**
* Reverted hurtsky's RCU changes - these were causing kernel oops'es
* Init.kaminari.sh updated a little

**1.0.9:**
* Some miscellaneous armv7 & sched tweaks
* Some more tweaks from hurtsky's sources

**1.0.8:**
* Some video driver updates
* Some armv7 updates

**1.0.7:**
* Bumped to 3.4.110
* Merged some cm fixes
* Dynamic Fsync has been gotten rid of
* Some other changes I don't remember

**1.0.6 Revision 2:**
* MSM hotplug ~~gloriously~~ returns
* Built with SaberMod 5.2

**1.0.6 Revision 1:**
* Modified fstab.qcom to allow the GPE rom to boot if /data is formatted to f2fs (and also allows stock to boot on ext4)

**1.0.6:**
* Built with Linux Mint 17.2 "Rafaela" (Previous versions were built with Ubuntu GNOME 15.04 "Vivid Vervet")
* Built with Linaro 4.9.4
* Disabled device check on installation
* Alucard hotplug says goodbye
* Intelliactive and darkness governors say goodbye too
* KSM says goodbye as well
* Decreased CPU voltages again

**1.0.5:**
* Increased CPU voltage values (They're still lower than usual, though. I increased them as an attempt to fix some random reboots on peregrine)
* Re-enabled Alucard Hotplug
* Switched back to lzo compression (For faster boot times)
* A bunch of audio tweaks (Some of them added in 1.03 - They fix a weird AudioFX bug)
* Some video driver tweaks too
* Forced noatime and nodiratime mount options to decrease write activity (and consequently flash memory wear)
* Added stereo call recording support
* Added psx2usb
* Added Trip'n'Droid I/O scheduler

**1.0.5 Beta 2:**
* Added some more undervolting
* RAM overclocked to 566 MHz (Only if the CPU is between 1.3-1.6 GHz)
* Slimbus overclock
* Re-enabled Fsync
* Added Dynamic Fsync
* Added Darkness and Impulse governors
* A few lowmemorykiller tweaks
* Torch is (very) slightly more powerful
* Headset High Perf Mode enabled by default

**1.0.5 Beta 1:**
* Added experimental CPU undervolting
* Disabled Fsync

**1.0.4:**
* Pegasusq and zzmoove say hi again
* Added Intelliactive and Intellidemand
* Enabled KSM configuration
* Fixed a bug where the GPE init.rc file was replaced with the Moto init.rc, causing all sorts of issues
* Init.kaminari.sh is back for some basic tweaks
* The modified init.qcom.post_boot.sh is now part of the installation
* Related to the change above: Default maximum frequency set to 1.4GHz and minimum set to 249MHz (After initial boot. They're still changeable via kernel adiutor, synapse, or command line)

**1.0.3:**
* MSM Hotplug is back
* Pegasusq and zzmoove say _arrivederci_ (Weren't working too well with cpu overclock)
* Miscellaneous bugfixes

**1.0.2:**
* AnyKernel is back and better than ever 
* Added USB Fast Charge
* Added Intelli Plug* - and with that, MSM Hotplug says _arrivederci_
* Added a bunch of Kcal tweaks/fixes
* Minor bricked hotplug tweak

**1.0.1:**
* Switched to a custom ArchiDroid 5.1 toolchain
* Switched to xz compression (smaller file size)
* More architecture-specific optimizations
* Added PCC interface for color calibration
* State notifier & bricked hotplug fixes

**1.0:**
* Built with a custom Linaro 4.9.4 toolchain
* Updated powersuspend to version 1.5
* Kcal updates
* Added some mutex tweaks
* Fixed a bug where gentle_fair_sleepers and arch_power weren't controllable
* ARM: Enabled unaligned access
* Updated f2fs driver

**1.0 Alpha 12:**
* Added msm_hotplug
* Removed anykernel (was causing weird bugs)
* Removed insecure adbd binary
* Removed init.kaminari.sh
* Removed samsung's exfat driver (wasn't working)

**1.0 Alpha 11:**
* Disabled mpdecision, alucard and mako hotplugs

**1.0 Alpha 10:**
* Finally fixed the AnyKernel zip not installing over the stock kernel (So from now on, all zips will use anykernel)
* Added proper init.d support
* Init.Kaminari.sh has been re-added and now works properly
* Attempt to add exFAT support
* Added Asynchronous Fsync (previously seen in @faux123's kitkat kernel, extracted from HTC kernels)

**1.0 Alpha 9:**
* Reverted Alpha 8's mpdecision changes
* Init.kaminari.sh is no more
* Now uses a raw boot.img for installation

**1.0 Alpha 8:**
* Fully disabled MPDecision
* Attempt to add init.d support

**1.0 Alpha 7:**
* Switched to Optimus Kernel's CPU-Boost
* Added Bricked Hotplug

**1.0 Alpha 6:**
* Built with -O3 flag again
* Re-added Powersuspend
* Added Mako Hotplug
* Added Alucard Hotplug
* Added CPU overclocking

**1.0 Alpha 5:**
* Re-added pegasusq and zzmoove
* Disabled device check on installation
* Changed default cpu governor to yankactive

**1.0 Alpha 4:**
* Built from scratch
* Bumped to 3.4.109
* Replaced Simple GPU Algo with Adreno Idler
* Added a bunch of devfreq tweaks
* Removed pegasusq and zzmoove

**1.0 Alpha 3:**
* Added back dt2w and s2w
* Added back headset high perf
* Added a few cpufreq tweaks
* Added cpu underclocking (up to 96MHz)

**1.0 Alpha 2:**
* Reverted to -O2 flag as -O3 was causing some build warnings
* Removed DT2W and S2W/S2S as they were buggy
* Removed Headset High Performance Mode
* Added PegasusQ and ZZMoove governors
* Fixed Simple_Ondemand crashes
* Added new adbd binary from @Chainfire's "adbd Insecure" app

**1.0 Alpha 1:**
* Regular and DT2W versions unified - there's only one version from now on
* Removed Intellidemand and Intelliactive as they were buggy
* State Notifier now enabled
* Disabled powersuspend
* More new dt2w/s2w commits
* New WiFi driver from Motorola
* Attempt to fix WiFi problems on Identity Crisis ROM

**0.99:**
* Added Intelliactive and Intellidemand governors (thanks to @hurtsky)
* Added State Notifier driver (also thanks to hurtsky)
* New s2w/dt2w commits (also thanks to hurtsky)
* Added Yankactive governor
* Re-enabled Conservative governor
* Replaced stock cpu-boost with its caf counterpart (Individual frequencies for each cpu core now)

**0.96b:**
* [Mori only] Fixed sweep2wake / Added sweep2sleep (apparently it's not working) - DT2W halfscreen is still broken
* [All versions] Fixed a duplicate line in init.kaminari.sh

**0.96:**
* Built from scratch + sources cleanup
* Built with Graphite and -O3 flags + Cortex-A7 optimizations
* Intellithermal now works
* Enabled Pipe flag
* Added custom HID drivers/support (Now you can use your phone as a USB keyboard/mouse)
* Added GPU overclock (533MHz) & underclock (100MHz)
* Now uses AnyKernel for installation
* Kexec Hardboot patch added (for multirom compatibility)
* Added a "Mori" build with Sweep2Wake and DoubleTap2Wake

**0.91:**
* Initial release
