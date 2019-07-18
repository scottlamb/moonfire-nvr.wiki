Note: Moonfire NVR will run on almost any hardware, under Linux, macOS, or likely any other POSIX-compatible system. It should support recording (if not on-camera motion detection) from any RTSP camera. And it currently has only one developer working very part-time toward its "minimum viable product" (see [open issues](https://github.com/scottlamb/moonfire-nvr/issues?q=is%3Aopen+is%3Aissue+milestone%3A1.0)), so it's not yet recommended as your first (or even only) NVR. Those are all good reasons to try it on hardware you already own before spending money!

# Full example setup

Here's an example setup with prices as of 10 Jul 2019. It totals $800, includes 4 cameras, and has room for expansion. (You'll also need: some determination, Ethernet cables, 1 or 2 free ports on your main home switch, and the effort to wire the cameras through your walls.)

   * $100: [Raspberry Pi 4 Starter Kit, 4 GB RAM, 32 GB flash](https://www.canakit.com/raspberry-pi-4-starter-kit.html)
   * $110: [WD 6TB Elements Desktop Hard Drive, USB 3.0](https://www.amazon.com/Elements-Desktop-Hard-Drive-WDBWLG0080HBK-NESN/dp/B076MPMZDV?th=1)
   * $70: [BV-Tech 10 Port PoE+ Switch](https://www.amazon.com/BV-Tech-Industrial-Switch-Gigabit-Ethernet/dp/B075FZQX14)
   * 4 X $130: [EmpireTech IP Camera IPC-HDW2231R-ZS 2MP Starlight IR Eyeball Network Camera English Version](https://www.amazon.com/EmpireTech-IPC-HDW2231R-ZS-Starlight-Eyeball-Network/dp/B07DRC93S8)

# NVR machine

There are a variety of machines which would work well:

  1. [Raspberry Pi 4 Model B](https://www.raspberrypi.org/products/raspberry-pi-4-model-b/), 2 GiB or 4 GiB models. This is the cheapest hardware you're likely to find. You'll need a board, case, power supply, flash card, USB enclosure, and hard drive. Consider buying and installing a real-time clock module. [This blog entry](https://www.jeffgeerling.com/blog/2019/raspberry-pi-4-needs-fan-heres-why-and-how-you-can-add-one) suggests you'll also want a fan.
  2. [ODROID-N2](https://www.hardkernel.com/shop/odroid-n2-with-4gbyte-ram/). This machine is noticeably faster and has a real-time clock built-in. You'll also need the power supply, case, RTC backup battery, and flash (eMMC or perhaps a SATA SSD alongside your hard drive in a 2-bay USB SATA enclosure).
  3. [Google Coral Dev Board](https://coral.withgoogle.com/products/dev-board/). This machine is noticeably pricier than the ODROID-N2 for a similar CPU, but it has a built-in neural processing unit which Moonfire NVR will likely take advantage of in the future.
  4. [NVIDIA Jetson Nano](https://developer.nvidia.com/embedded/jetson-nano-developer-kit). NVIDIA's reputation for support is not as good, but this has a nice CPU and some GPU power for possible use in machine learning. 
  5. a used [Intel NUC](https://www.ebay.com/b/Intel-NUC-PC-Desktops-All-In-One-Computers/179/bn_55175764). New Intel NUCs are considerably more expensive than new ARM single-board computers. But you can likely find a used older model for $200–$300 with RAM, SSD, case, and power supply included that will be considerably faster than brand-new ARM hardware.

A few things to consider:

   * support. Raspberry Pi, ODROID, and Intel have particularly good reputations for supporting their machines.
   * RAM. Moonfire NVR can run on a 1 GiB machine. However, given that there there are no prebuilt binaries available yet, you will also need to compile it. 1 GiB may not be enough, or you may have to use [zram](https://en.wikipedia.org/wiki/Zram) or swap to stretch it. 2 GiB should work; 4 GiB is very comfortable.
   * CPU speed. Again, Moonfire NVR is undemanding to run, but compiling it on the Raspberry Pi is noticeably slow. Intel processors are still the best.
   * USB3. On-NVR motion detection is still unimplemented (see [issue #30](https://github.com/scottlamb/moonfire-nvr/issues/30)) but likely will work best with a [Coral USB Accelerator](https://coral.withgoogle.com/products/accelerator/) or similar plugged into a USB port. You'll likely also connect the hard drive via USB. USB2 bandwidth would be tight, so look for systems with at least two USB3 ports.
   * Real-time clock with battery backup. It's best if your system can start up from power failure with no Internet connection and have an accurate time immediately. Note the Raspberry Pi 4 doesn't have a real-time clock, although [add-ons](https://learn.adafruit.com/adding-a-real-time-clock-to-raspberry-pi/overview) are available.
   * Low power draw. You'll likely run your NVR 24x7, so larger used hardware that seems like a good bargain at first may not be so cheap in the long term.

# Hard drives

Avoid:

   * [SMR (shingled magnetic recording)](https://en.wikipedia.org/wiki/Shingled_magnetic_recording), particularly if you will be recording more than eight streams (eg the main and sub streams of more than four cameras) to the drive. Drives may not advertise if they use SMR or not, so try online searches for the model number and SMR. For example, the [Seagate ST4000DM004](https://www.seagate.com/www-content/product-content/barracuda-fam/barracuda-new/en-us/docs/100805918d.pdf) is not advertised as SMR, but [a Google search for "ST400DM004 SMR"](https://www.google.com/search?q=ST4000DM004+SMR) reveals several threads in which folks conclude from its observed performance, per-platter density, and cache size that it is an SMR drive.

Look for:

   * surveillance-rated drives such as the [WD Purple series](https://www.wd.com/products/internal-storage/wd-purple-surveillance-hard-drive.html) or [Seagate Skyhawk Surveillance series](https://www.seagate.com/internal-hard-drives/hdd/skyhawk/). They're not strictly necessary, but they may last longer for Moonfire NVR's workload, and they don't use SMR.
   * large capacity.
   * long warranties.

Doesn't matter:

   * rotational speed. You don't need more expensive 7200-rpm drives; 5400 rpm is fine.

If connecting via USB, prefer USB3 over USB2.

You might buy an internal hard drive and USB3 enclosure separately. If so, consider a [2-bay enclosure or docking station](https://www.amazon.com/Inateck-Docking-Station-Offline-Function/dp/B06XYL599P/). This gives you the ability to add a second hard drive or put your database on a [SATA SSD](https://www.amazon.com/Crucial-BX500-240GB-2-5-Inch-Internal/dp/B07G3KRZBY) rather than the slower and less reliable SD-Card or eMMC common with ARM single-board computers.

# PoE switches

Look for a switch with:

   * [PoE](https://en.wikipedia.org/wiki/Power_over_Ethernet) ports for the cameras. Note it's common for switches to have PoE on only some ports; make sure there are enough for your planned camera use. You don't need gigabit Ethernet for the cameras; "fast Ethernet" (100 Mbit/sec) is plenty.
   * at least 1 gigabit Ethernet port. You will connect the switch to your NVR and/or to the rest of your LAN.
        * be careful: many switches have uplink switches that are 1000baseX (for fiber optic cabling) rather than 1000baseT (for more familiar cat6 cables and RJ-45 connectors). You'll need matching hardware to use them. Additionally, sometimes there's a pair of ports of different types where only one can be used at a time.
        * if you connect the switch only to your NVR, you'll also need a second network interface on the NVR to connect it to your LAN. A [USB Gigabit Ethernet Adapter](https://www.amazon.com/Cable-Matters-Ethernet-Adapter-Supporting/dp/B00BBD7NFU) might do if you have a free USB3 port.
        * if you connect the camera switch to your main home switch, check if your main home switch supports VLANs. Cameras tend to be very insecure; the ideal setup isolates them to a VLAN which can't access the Internet or other network devices in your home. An inexpensive [OpenWRT](https://openwrt.org/)-capable wireless router can fill this role.
        * if you connect the camera switch _only_ to the rest of your network, make sure you have a second free port on your main switch to plug in the NVR.
   * fanless operation or quiet fans. Some PoE switches can be uncomfortably loud for a home closet.
   * a good warranty.
   * nice-to-have: VLAN support and a port for both your NVR and the rest of your network.

# Cameras

Look at the [IP Cam Talk Cliff Notes](https://ipcamtalk.com/wiki/ip-cam-talk-cliff-notes/) and browse their [IP Cameras forum](https://ipcamtalk.com/forums/ip-cameras.4/). Look at the "Cameras: *&lt;brand&gt;*" pages here for any Moonfire NVR-specific notes, but any newer Dahua or Hikvision camera is likely to work reasonably well with Moonfire NVR.