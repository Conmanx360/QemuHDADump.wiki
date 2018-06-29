To be written in the very near future, right now a placeholder.

# Check if Your Processor Supports VFIO
If you have an Intel processor, check the [Intel Ark](https://ark.intel.com/) page for your processor, and check that Intel Virtualization Technology for Directed I/O (VT-d) says Yes, like below:
![](https://i.imgur.com/TIqrKJ1.png)


AMD doesn't seem to have a similar site to ARK, but, you can check this [Wikipedia page](https://en.wikipedia.org/wiki/List_of_IOMMU-supporting_hardware) to see if your processor supports it. Most AMD processors seem to support it.

# Setup VFIO for Your Soundcard
With that out of the way, now we need to prevent the regular sound card driver from loading, and then before running the virtual machine, load the vfio module.

First, we'll need to get the slot number and pci-id for your sound card, which you can get by running lspci -nn, an example of my output is below:
![](https://i.imgur.com/EuPD6C9.png)

As you can see, my Creative Labs SB Recon3D (which is a Sound Blaster Z) has the slot number of "07:00.0". If you're interested in what these numbers mean, from the lspci man page:

`The name of the slot where the device resides ([domain:]bus:device.function).`

You can also see the numbers [1102:0012], which is the pci-id. The first four digits are the vendor, and the last four are the device. This really doesn't matter in our case, but it's good information to know.

Now, with that out of the way, we'll need to edit our grub.cfg to load the module "pci-stub" to the sound card on boot up to prevent it from being used by anything else. Here's what I have in my grub config so far:

`GRUB_CMDLINE_LINUX_DEFAULT="nomodeset quiet splash pci-stub.ids=1102:0012"`





# Setup qemu Virtual Machine

# Run the Program

# Optional: Send me the Dump for Creative Sound Cards
Here's the page on how to send me a dump [page](https://github.com/Conmanx360/QemuHDADump/wiki/For-Creative-cards:-How-to-send-me-a-dump)