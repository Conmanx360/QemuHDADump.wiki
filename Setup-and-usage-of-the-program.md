This is a guide to setting up vfio, creating a virtual machine, and eventually using QemuHDADump. You can pick and choose the parts you need, as this may be too much info for some. If you feel I haven't been comprehensive enough and need help, feel free to email me at conmanx360@gmail.com . I will try to answer questions as best as I can. If you want the fastest results, I would recommend you Google for what you need, because there are many other articles on this stuff out there.

# Check if Your Processor Supports VFIO
If you have an Intel processor, check the [Intel Ark](https://ark.intel.com/) page for your processor, and check that Intel Virtualization Technology for Directed I/O (VT-d) says Yes, like below:
![](https://i.imgur.com/TIqrKJ1.png)


AMD doesn't seem to have a similar site to ARK, but, you can check this [Wikipedia page](https://en.wikipedia.org/wiki/List_of_IOMMU-supporting_hardware) to see if your processor supports it. Most AMD processors seem to support it.

If your processor doesn't support it, then you won't be able to get the traces or use pci passthrough.
# Setup VFIO for Your Soundcard
With that out of the way, now we need to prevent the regular sound card module from loading, and then before running the virtual machine, load the vfio module.

First, we'll need to get the slot number and pci-id for your sound card, which you can get by running lspci -nn, an example of my output is below:
![](https://i.imgur.com/EuPD6C9.png)

As you can see, my Creative Labs SB Recon3D (which is a Sound Blaster Z) has the slot number of "07:00.0". If you're interested in what these numbers mean, from the lspci man page:

`The name of the slot where the device resides ([domain:]bus:device.function).`

You can also see the numbers [1102:0012], which is the pci-id. The first four digits are the vendor, and the last four are the device. This really doesn't matter in our case, but it's good information to know.

Now, with that out of the way, we'll need to edit our grub config to load the module "pci-stub" to the sound card on boot up to prevent it from being used by anything else. To do this, we'll need to edit the file 'grub' located in '/etc/default'. You'll need superuser to do this, and you can use whatever your favorite text editor is. Edit the line
`GRUB_CMDLINE_LINUX_DEFAULT=` and at the end of the arguments in quotations, add:

`pci-stub.ids=your:pci-id`
  
Here's what I have in my grub config for example:

`GRUB_CMDLINE_LINUX_DEFAULT="nomodeset quiet splash pci-stub.ids=1102:0012"`

Now, if you have an Intel processor, you'll also want to add:

`intel_iommu=on`

and for AMD you'll instead want to use:

`amd_iommu=on`

After the pci-stub.ids argument. Here's a picture of my grub file for reference:
![](https://i.imgur.com/BGLkXhA.png)

Now, run:

`sudo update-grub`

And on your next boot, the sound card will be loaded with the pci-stub module. From here, we can now get to setting up qemu. To undo this, just edit the 'etc/default/grub' file, remove the added arguments, and run 'sudo update-grub' again.

To bind the vfio module to the device, I use a script called vfio-bind.sh . Here's what it looks like:

```
modprobe vfio-pci

for dev in "$@"; do
        vendor=$(cat /sys/bus/pci/devices/$dev/vendor)
        device=$(cat /sys/bus/pci/devices/$dev/device)
        if [ -e /sys/bus/pci/devices/$dev/driver ]; then
                echo $dev > /sys/bus/pci/devices/$dev/driver/unbind
        fi
        echo $vendor $device > /sys/bus/pci/drivers/vfio-pci/new_id
done
```
You can use the script like this:

`sudo ./vfio-bind.sh 0000:slot:number.from-above`

So, in my case, where my slot number was '07:00.0' I would do:

`sudo ./vfio-bind.sh 0000:07:00.0`

# Compiling qemu From Source
Now, we're going to need to compile qemu with tracing support. This part isn't too difficult, the only difficulty is getting the dependencies necessary to build it. On Ubuntu, this isn't much of an issue, as you can just type:

`sudo apt-get build-dep qemu`

I don't know much about other distros, but I'm sure there's a similar system. If this is an issue, contact me, and I may be able to just send you my build.

With that hopefully out of the way, now you should download the source code of qemu. It's available [here](https://www.qemu.org/). I'm currently using 2.12.0, but I'm sure any more recent version would work. Once you download it, extract it into a folder using `tar -xvf insert-qemu-version-here.tar.xz`. 

Inside the folder, we now need to configure what we are going to compile. This is accomplished by running the local configure script. For this program, since we need tracing, here's what that'll look like:

`./configure --enable-trace-backends=log --target-list=x86_64-softmmu`

This will compile for the x86_64 architecture, and with the trace-backend sent to stderr. After this, you'll want to run the `make` command, and if you have a multi-core system, run it with the argument -jn, with n being the number of cores/threads you have + 1. So, on my 4790k, which has 4 cores and a total of 8 threads, I would do:

`make -j9`

This will speed up the process quite a bit. Some people may already know this, but I didn't when I started, so I figure it's good info for those who haven't done this before. 

When that finishes, you have two options. You can either install it, with `sudo make install` or run it from the local directory x86_64-softmmu. I would recommend installing it for ease of use, but you don't have to.

# Setting up a Virtual Machine
If you already have a virtual machine setup, or already know how to do this, you can skip this part. This is for people who are new to using qemu from the command line.

First, we're going to want to create a hard drive image for our virtual machine. This can be accomplished with the program qemu-img. Here's the command I ran:

`qemu-img create -f qcow2 virtual-machine.img 20G`

This creates a 20 gigabyte qcow2 disk image that I've named 'virtual-machine'. You can rename it to whatever you want. Just make sure you make it big enough to install whatever operating system you're going to be using. 

Now, to startup qemu, you'll need an iso for the operating system that you plan to install. In this case, I downloaded the one for Windows 10 from Microsoft's website. Run qemu with this command:

`qemu-system-x86_64 -enable-kvm -hda virtual-machine.img -cdrom /path/to/iso -m 4G -smp 4`

To break this down: -enable-kvm uses the kernel virtual machine interface, which is a lot faster than default qemu. -hda is the disk drive, in this case, the one we created with qemu-img, virtual-machine.img. Then, we have -cdrom, which should point to the iso of the operating system we want to install. -m can be any amount of memory, but make sure you have enough. 4G is 4 gigabytes, 512M is 512 megabytes, etc. Now, we have -smp. This is how many cores you wish to give to the virtual machine. You can leave this out if you just want to use a single core.

With that out of the way, go ahead and go through the steps to install the operating system on the virtual machine. 
When it's finished, you'll want to change the startup command so the install CD is no longer present. I'd suggest making a startup script, for example, I've named mine startvm.sh. Here's what it looks like:

```
#!/bin/bash

sudo qemu-system-x86_64 -enable-kvm -hda virtual-machine.img -m 4G -smp 4  -device vfio-pci,host=0000:07:00.0,x-no-mmap=true -trace events=/home/connor/Virtual\ \Machines/events.txt -monitor stdio
```

Now, let's break down the extra options. -device is for our vfio device, in this case the same sound card slot ID that we used in vfio-bind.sh. We want the option of x-no-mmap=true on that device, because if the device is mmap'd, we can't get the traces. This forces each access to be mapped through qemu, so it can be traced. Next, we have the -trace argument. This should point to a file that's laid out like this:

```
-vfio_region_read
vfio_region_write
```
Now, this is just an example, because you really only need vfio_region_write for this program. But basically, you put any traces that you want to see come out of stderr in this file, and if you want a trace in the file, but want it to be ignored, put a '-' before it, like vfio_region_read above.

Lastly, we have the argument -monitor stdio, which sends the qemu monitor output to stdio. This monitor is used to send commands to qemu to dump the memory in the CORB buffer, which contains the HDA verbs that we want.

So, with that all setup, start your virtual machine, install the drivers for your sound card, and then, we'll move onto actually getting the verbs.

# Run the Program

Now, with your virtual machine setup and the drivers for your sound card installed, we can begin the process of actually using the program. Download the program, and put it into the same directory as your virtual machine startup script. Now, check what virtual terminal you are on using the command `tty`, like this:
![](https://i.imgur.com/GITcPDG.png)

As you can see, I am on `/dev/pts/5`. This will be the terminal that QemuHDADump will send the dump commands to. Now, with that, you can begin running the program like this:

`sudo ./script-for-qemu.sh 2>&1 >/dev/null | ./QemuHDADump /dev/pts/5`

Breaking this down, first, the 'script-for-qemu' is your startup script, or you can just use the startup commands yourself, but they get pretty lengthy. `2>&1 >/dev/null` redirects stderr, which is where the logs are, to stdout, and redirects stdout to /dev/null so it doesn't clutter up QemuHDADump's input. Next, the output of qemu's stderr is piped into the input of QemuHDADump, and QemuHDADump is given the address of the current terminal to write commands back to.

As this runs, you should begin seeing files named 'frame00' and up begin to popup in the folder you ran it from. These are the CORB and RIRB buffer dumps. 

# Optional: Send me the Dump for Creative Sound Cards
Here's the page on how to send me a dump [page](https://github.com/Conmanx360/QemuHDADump/wiki/For-Creative-cards:-How-to-send-me-a-dump)