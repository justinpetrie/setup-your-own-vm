<u>Reflection - VM1 Installation*</u>

**What OS is your VM running?**
Ubuntu 24.04 LTS (Noble Numbat) (ARM 64-bit)

**What challenges did you face while creating your VM? What troubleshooting steps did you take to resolve those challenges and what did you research?**
Certain GitHub command lines weren't working for me in the pre-setup phase, but I adjusted them accordingly. Afterward, I needed to allow a few permissions for the VM to open properly. Otherwise, I did not need to troubleshoot anything.

**How much RAM and hard disk space did you allocate to your VM? Why did you choose these amounts?**
4GB of RAM and 32GB of hard disk space were allocated to the Ubuntu VM because these were the recommended amounts, and my computer is rather new with plenty of free space for these programs to run efficiently at these parameters.

**What do you think would happen if you allocated too much RAM to your VM?**
I think allocating too much RAM to the Ubuntu VM would cause my Sequoia OS to slow while running the VM and cause issues when multitasking between the two.

<u>Reflection - Configuring Your Ubuntu VM</u>

**What settings did you change and why?**
After adding all the necessary VirtualBox Guest Additions to improve overall performance, I activated the Bidirectional Clipboard feature to allow myself to more seamlessly copy data to and from the Ubuntu VM and my computer's OS. I did not however enable 3D acceleration as suggested, as even at the minimum amount of necessary video memory required (128 MB), the VM would crash before booting up. Troubleshooting this issue online and within Ubuntu's boot startup did not change the outcome, but I did adjust the display settings to enable dynamic screen resizing which dramatically improved my view of the interface.

**How did your VM perform before and after changing the settings?**
After adding the VirtualBox Guest Additions, the Ubuntu interface's graphics slightly improved, and overall performance and viability was more stable than in the initial download from the optical disk.

**What other settings do you think could be important for optimizing a VM’s performance?**
Other settings that could optimize the VM's performance and/or streamline my workflow include creating shared folders to streamline file exhange between the host and guest as well as deleting any unnecessary files that may find their way into the VM itself.

<u>Reflection - VM2 Installation</u>

**What OS is your VM running?**
CentOS Stream 9

**What challenges did you face while creating your VM? What troubleshooting steps did you take to resolve those challenges and what did you research?**
Finding the appropriate download link from the CentOS website was confusing at first as there were multiple options, but no further issues were run into during the installation process.

**How much RAM and hard disk space did you allocate to your VM? Why did you choose these amounts?**
At first, I allocated 4 GB of RAM because 2 GB seemed too little, but I noticed performance issues with my main operating system when running different VMs at once. This was more of a test for my own purposes, so I ended up allocating 2 GB and it streamlined functionality a bit better.

**What do you think would happen if you allocated too much RAM to your VM?**
I did at first! I saw in real time my computer's latency increase when toggling between certain programs.

<u>Reflection - Configuring Your CentOS VM</u>

**What settings did you change and why?**
I allocated only 20 GB of Virtual Hard Disk space because I couldn't justify more with my intended use cases for this particular VM. As with my Ubuntu VM, this VM also did not support enabling 3D acceleration. Once again toggling between video memory allocation, I was not able to find a solution, but upon further research, the VirtualBox application itself may have something to do with how it runs on my host OS (Mac Sequoia with M4 chip).

**How did your VM perform before and after changing the settings?**
By altering the settings above, it helped improve performance latency issues as I ran each separate VM simultaneously.

**What other settings do you think could be important for optimizing a VM’s performance?**
Other settings that could optimize the VM's performance and/or streamline my workflow include creating shared folders to streamline file exhange between the host and guest as well as deleting any unnecessary files that may find their way into the VM itself.