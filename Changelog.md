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
* Built with -O3 flag. XZ compression will stay (If you don't mind the slightly greater boot time)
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
* Dynamic Fsync has been gotten rid of (Was just a placebo)
* Some other changes I don't remember

**1.0.6 Revision 2:**
* MSM hotplug ~~gloriously~~ returns
* Built with SaberMod 5.2

**1.0.6 Revision 1:**

**1.0.6:**
* Built with Linux Mint 17.2 "Rafaela" (Previous versions were built with Ubuntu GNOME 15.04 "Vivid Vervet")
* Built with Linaro 4.9.4
* Disabled device check on installation
* Alucard hotplug says goodbye
* Intelliactive and darkness governors say goodbye too (The former was sticking to the max frequency all the time)
* KSM says goodbye as well (It's known to break camera if enabled)
* Decreased CPU voltages again (Since the shutdowns on peregrine are due to dt2w - NULL pointer dereference)

**1.0.5:**

**1.0.5 Beta 2:**

**1.0.5 Beta 1:**

**1.0.4:**

**1.0.3:**

**1.0.2:**

**1.0.1:**

**1.0:**

**1.0 Alpha 12:**

**1.0 Alpha 11:**

**1.0 Alpha 10:**

**1.0 Alpha 9:**

**1.0 Alpha 8:**

**1.0 Alpha 7:**

**1.0 Alpha 6:**

**1.0 Alpha 5:**

**1.0 Alpha 4:**

**1.0 Alpha 3:**

**1.0 Alpha 2:**

**1.0 Alpha 1:**

**0.99:**

**0.96b:**

**0.96:**

**0.91:**

