---
title: "Linux Real-Time Kernel Build and Install Tutorial"
date : '2025-03-25T14:59:03-06:00'
coverAlt: "Penguin holding up an alarm clock standing next to a desktop computer"
coverCaption: "Real-time compute means determinism and reduced latency."
draft: false
---


## Intro
<!-- **I. Introduction**

* Briefly explain what a real-time kernel is and its benefits (low latency, determinism) for specific applications (e.g., audio/video production, robotics, industrial control).
* Mention the purpose of this tutorial: to guide users through the complete process of downloading, patching, building, installing, and setting up a custom real-time Linux kernel.
* Clearly state the prerequisites (e.g., basic familiarity with the Linux command line, necessary development tools like `build-essential`, `git`, `wget`, `make`, `gcc`, `bc`, `libncurses5-dev`, `flex`, `bison`, `openssl libssl-dev`, `libelf-dev`, `autoconf`, `automake`, `libtool`, `pkg-config`, `zlib1g-dev`). -->


{{< lead >}}
Ever had a thread miss a deadline by *just enough to ruin your day*?
{{< /lead >}}


The standard Linux kernel is optimized for throughput and not for real-time responsiveness. It is *incredibly fast*, just not *punctual*. For use cases such as **robotics**, **audio/video processing**, **industrial control systems**, or other **latency-sensitive applications**, this lack of determinism can be a significant limitation. 

<br>

{{<lead>}}
If '*eventually*' isn't good enough for your application, we need to talk about **real-time**. That's where the **PREEMPT-RT** (Real-Time) patch comes in.
{{</lead>}}


The **PREEMPT-RT** patch transforms the standard Linux kernel into a real-time kernel by improving the kernel’s preemption behavior and reducing interrupt latencies. This enables developers to build systems that can meet strict timing constraints reliably, without requiring specialized real-time operating systems.

In this tutorial, I’ll walk through the process of downloading, configuring, compiling, and installing a real-time patched Linux kernel from source for robotics applications.

<br>

 
> [!NOTIFY] Real-time is now mainstream (11/2024)
> As of Linux kernel version [6.12](https://kernelnewbies.org/Linux_6.12), the **PREEMPT-RT** patch has been fully integrated into the mainline kernel --- meaning that it's no longer necessary to apply the patch manually. However, there are still valid reasons to build a custom kernel with the **PREEMPT_RT** patch applied:
> 
> - You're working with an older kernel version for compatibility reasons.
> - You need to manually apply or test the patch against a specific version.
> - You want to learn the process for educational or debugging purposes.
> 


## Prerequisites

### Required knowledge

Comfortability with terminals (`bash`), and familiarity with operating systems, Linux, and real-time compute concepts.

### Required software

Enter the following into a terminal to download and install the necessary packages to build a linux kernel:

```bash
sudo apt install build-essential git wget make gcc bc libncurses5-dev flex bison openssl libssl-dev libelf-dev autoconf automake libtool pkg-config zlib1g-dev mokutil
```

> [!WARNING] Disable Secure Boot
> Make sure Secure Boot is disabled on the target machine.
>
> Run the following command to check: `mokutil --sb-state`. If enabled, enter the target machine BIOS and disable Secure Boot.

> [!IMPORTANT] A note on the kernel version
> It's important to note that at the time of writing (March 2025), Ubuntu 24.04 ships with Linux kernel version **6.8** and the latest LTS version of the **PREEMPT_RT** patch is **6.12.16-rt9**.
>
> For sake of simplicity, the tutorial assumes you are building a **PREEMPT_RT** patched Linux kernel for a target machine running **Ubuntu 24.04 Noble Numbat**.
> 

<br>

## Downloading the Kernel Source and Real-Time Patch
<!-- Downloading the Kernel Source and Real-Time Patch**

* **A. Downloading the Vanilla Linux Kernel:**
    * Explain how to identify and choose an appropriate kernel version from the official kernel archives ([https://www.kernel.org/](https://www.kernel.org/)).
    * Provide the `wget` command example to download the desired kernel source (e.g., `wget https://www.kernel.org/pub/linux/kernel/v6.x/linux-6.x.tar.xz`).
    * Explain how to verify the integrity of the downloaded file using checksums (e.g., SHA256).
    * Demonstrate how to extract the kernel source using `tar`.
* **B. Downloading the Real-Time Patch:**
    * Explain where to find the real-time patches (e.g., from the Real-Time Linux Wiki: [https://wiki.linuxfoundation.org/realtime/start](https://wiki.linuxfoundation.org/realtime/start)).
    * Explain how to choose the correct patch version that corresponds to the downloaded kernel version.
    * Provide the `wget` command example to download the appropriate real-time patch (e.g., `wget https://www.kernel.org/pub/linux/kernel/projects/rt/6.x/patch-6.x.y-rtZZ.patch.xz`).
    * Explain how to decompress the patch file using `xz`. -->

Choosing the correct kernel and **PREEMPT-RT** patch version is important in producing a real-time kernel that works successfully on the target machine.

Create a directory in your home directory to download and store the Linux kernel and **PREEMPT_RT** patch.

```bash
cd && mkdir kernel && cd kernel
```

### The Kernel

Ideally, you should choose the version currently being used by the target machine or higher.

To see the kernel version of the target machine, input into a terminal:

```bash
# Should return kernel version i.e. `6.x.y-generic`
uname -r
```

Take a look at the **PREEMPT_RT** versions [here](https://wiki.linuxfoundation.org/realtime/preempt_rt_versions). The right half of the page should contain all the **PREEMPT_RT** versions. Choose a version that the target machine uses or higher. Ideally, the Latest Stable Version should be chosen if possible, which you may see on the [start](https://wiki.linuxfoundation.org/realtime/start) page.

The **PREEMPT_RT** versions should appear as links -- clicking them will lead you to an archive where you may download the patch file in different formats. Download the patch by simply clicking the file ending in `.patch.xz`.

Extract the patch file from the `.xz` archive by entering into the terminal:

```bash
# Where x, y, z, and Z represent the version numbers of the patch
tar -xvf patch-6.x.y-rtZZ.patch.xz
```

Now once we have a version decided, go to the [kernel archives](https://www.kernel.org/pub/linux/kernel) and navigate to the directory containing the kernel source file for your chosen version. Find the kernel source version that matches the chosen patch (i.e. for `patch-6.12.16-rt9`, find `linux-6.12.16`) and download the archive file (ending in `.tar.xz`).


## Patching the Kernel
<!-- **III. Patching the Kernel**

* Navigate into the extracted kernel source directory using the `cd` command.
* Explain the purpose of the `patch` command.
* Provide the exact command to apply the real-time patch to the kernel source (e.g., `sudo patch -p1 < ../patch-6.x.y-rtZZ.patch`).
* Explain how to identify and troubleshoot potential patching errors. -->

> [!IMPORTANT] Moving forward
> The rest of the tutorial uses the combination listed below as an example moving forward. (The instructions will work with any version,
> just make sure they match):
> 
> - Linux kernel source files for version **6.12.16**
> - **PREEMPT_RT** patch version **6.12.16-rt9**

The following instructions will work so long as the kernel version and associated patch are the correct version.

After unpacking the patch file, navigate to the kernel source directory:

```bash
cd linux-6.12-16/
```

Patch the kernel using the **PREEMPT_RT** patch file:

```bash
patch -p1 < ../patch-6.12.16-rt9.patch
```

The kernel source files will then be modified to enable changes meant for real-time behaviours.

## Configuring the Kernel

The custom kernel can be configured to include certain features, drivers and subsystems. The following steps describe configuration settings for a custom real-time kernel, mostly inspired by the [ROS2 community-led guide](https://docs.ros.org/en/humble/Tutorials/Miscellaneous/Building-Realtime-rt_preempt-kernel-for-ROS-2.html).

It is a good idea to copy existing kernel configuration options into the new one. Copy the currently used config into the Linux kernel source folder:

```bash
# Where x, y are your kernel version (see `uname -r`)
sudo cp /boot/config-6.x.y-generic .config
```

Next, invoking `make oldconfig` will compare the current `.config` file against the new kernel source and prompts the user for options that were not found in it (i.e. new features). The following command invokes the `oldconfig`, automatically saying **yes** to any prompts received:

```bash
yes '' | make oldconfig
```

Compile and enter the **menuconfig**:

```bash
make menuconfig
```

Find and follow the configuration below:

```bash
# Enable CONFIG_PREEMPT_RT
 -> General Setup
  -> Preemption Model (Fully Preemptible Kernel (Real-Time))
   (X) Fully Preemptible Kernel (Real-Time)

# Enable CONFIG_HIGH_RES_TIMERS
 -> General setup
  -> Timers subsystem
   [*] High Resolution Timer Support

# Enable CONFIG_NO_HZ_FULL
 -> General setup
  -> Timers subsystem
   -> Timer tick handling (Full dynticks system (tickless))
    (X) Full dynticks system (tickless)

# Set CONFIG_HZ_1000
 -> Processor type and features
  -> Timer frequency (1000 HZ)
   (X) 1000 HZ

# Set CPU_FREQ_DEFAULT_GOV_PERFORMANCE [=y]
 ->  Power management and ACPI options
  -> CPU Frequency scaling
   -> CPU Frequency scaling (CPU_FREQ [=y])
    -> Default CPUFreq governor (<choice> [=y])
     (X) performance
```

Save and exit from the menu.

Before moving onto the compilation step, the following configurations need to be manually changed, otherwise you may receive a build error. In the kernel source directory, invoke the following:

```bash
scripts/config --disable SYSTEM_TRUSTED_KEYS
scripts/config --disable SYSTEM_REVOCATION_KEYS
scripts/config --set-str CONFIG_SYSTEM_TRUSTED_KEYS ""
scripts/config --set-str CONFIG_SYSTEM_REVOCATION_KEYS ""
```

## Building the Kernel
<!-- **V. Building the Kernel**

* Explain the process of compiling the kernel source code.
* Provide the `make` command examples for building the kernel and modules:
    * Basic build: `make` (mention the potential for long build times and suggest using the `-j` flag for parallel compilation, e.g., `make -j$(nproc)`).
    * Building modules: `make modules`
* Provide instructions to build into debian packages also
* Explain how to handle potential build errors and where to look for logs. -->

There's a couple different ways to build/compile the custom kernel:

### Basic Build

This is the most common way to build and install kernel software. Simply invoking `make` will begin the build process, but depending on your target machine hardware, this will take a significant amount of time (**~20min - 1hr+**). Thankfully, there is a way to optimize the build process.

Invoking the following will utilize all available cores of your target machine CPU:

```bash 
make -j$(nproc)
```

- The `-j` flag indicates a parallel compilation and is followed by a number indicating the number of cores to utilize
- The `nproc` utility will return the number of available cores on your Linux machine

> [!WARNING]
> Using all your cores might make your laptop fans sound like they're preparing for takeoff, and build errors can fly past the screen faster than you can read them. 

### Debian Build (`bindeb-pkg`)

The kernel may be compiled into debian packages instead, making the kernel build more intuitive to install, and transferable to similar/identical machines. This is especially powerful, in that the kernel will no longer have to be built if you wish to use the custom kernel on several identical/similar machines.

Simply add the `bindeb-pkg` argument to the build command:
```bash
make -j$(nproc) bindeb-pkg
```

> [!WARNING]
> You may run into an error later when installing the kernel modules. Edit the `.config` to change the following lines:
> ```
> CONFIG_MODULE_COMPRESS_NONE=y
> # CONFIG_MODULE_COMPRESS_ZSTD is not set
> ```
> 
> Next, rebuild the kernel and continue.
> See [this thread](https://stackoverflow.com/questions/76587960/failed-to-install-kernel-modules) on the topic.

## Installing the Kernel and Modules
<!-- **VI. Installing the Kernel and Modules**

* Explain the process of installing the compiled modules and the kernel image.
* Provide the `make` commands for installation (usually requiring `sudo`):
    * Install modules: `sudo make modules_install`
    * Install kernel: `sudo make install` (explain that this typically updates the bootloader). 
    * -->

Once compiled with no issues, you may install the kernel modules:

```bash
sudo make modules_install
```

Then, install the kernel itself:

```bash
sudo make install
```

## Updating the Bootloader
<!-- **VII. Updating the Bootloader**
* Explain the role of the bootloader (e.g., GRUB) in selecting the kernel to boot.
* Provide the commands to update the bootloader configuration so that the new real-time kernel is available as a boot option (the exact command might vary depending on the distribution, e.g., `sudo update-grub` on Debian/Ubuntu, `sudo grub-mkconfig -o /boot/grub/grub.cfg` on other systems). -->

![GRUB Menu](Default-Grub-Bootloader-Screen-Ubuntu-24-04.png "GRUB Menu")
You may have encountered a menu when first booting Ubuntu (or any Linux distribution).

### GRUB
The ***GRand Unified Bootloader*** (**GRUB**) is used by Ubuntu (and most Linux distributions). On boot, the **GRUB** menu can appear, allowing you to:
- Choose the operating system (common use case for dual boot Linux + Windows machines)
- Select different kernel versions installed on the system

Once the kernel is installed, update **GRUB**:
```bash
sudo update-grub
# Or sudo update-grub2
```

**GRUB** should now generate a menu entry for the newly installed custom kernel.

### Automatic Kernel Selection
For those working on real-time systems on Linux machines, where the systems are often headless (i.e. robotics), accessing the menu and selecting the new real-time kernel is not ideal. 

To automatically select the newly installed real-time kernel, simply reconfigure the default menu selection.

#### Find the Menu Entry 
Find the new menu entry for your newly installed real-time kernel in the **GRUB** menu:
```bash
sudo gnome-text-editor /boot/grub/grub.cfg
```

Look for the menu entry:
```submenu 'Advanced options for Ubuntu'```

Scroll further down until you find the menu entry for your custom real-time kernel:
```menuentry 'Ubuntu, with Linux 6.12.16-rt9'```

#### Change the Default Kernel on Boot
Edit the **GRUB** menu config:
```bash
sudo gnome-text-editor /etc/default/grub
```

Find the `GRUB_DEFAULT` parameter and modify it to select your new kernel:
```bash
GRUB_DEFAULT="Advanced options for Ubuntu>Ubuntu, with Linux 6.12.16-rt9"
```

Save the file and in a terminal, update the **GRUB**:
```bash
sudo update-grub
# or sudo update-grub2
```

Reboot the machine to test the **GRUB**. You may see the **GRUB** menu on boot, with the `Advanced options for Ubuntu` menu highlighted by default, which is a good sign.
```bash
sudo reboot
```


Login and check the currently running kernel. It should now return the new real-time kernel version.
```bash
uname -r
# Should return `linux-6.12.16-rt9`
```


## Conclusions and Going Further
<!-- 
* Suggest basic tests to verify the responsiveness and low latency of the real-time kernel (e.g., using tools like `cyclictest`).
* Mention potential further configurations or optimizations depending on the user's specific use case.
* Provide common troubleshooting tips for potential issues during the process (e.g., dependency errors, patching failures, bootloader problems).
* List helpful resources for further learning and support (e.g., the Real-Time Linux Wiki, kernel documentation, relevant forums).
  * Mention cpu/core affinity setting
  * Mention thread/process priority setting
  * Mention memory locking
* Summarize the steps involved in building and installing a real-time kernel.
* Reiterate the benefits of using a real-time kernel for specific applications. 
-->

You should now hopefully have a custom kernel for supporting your real-time applications :partying_face:

The following sections expand on testing, further configuration setup, and additional resources.

### Setting Up User Permissions
By default, Linux systems do not allow normal users to set high thread process priorities and/or lock their memory. Control loops/threads, like those managed by the [`ros2_control` Controller Manager](https://control.ros.org/rolling/doc/ros2_control/controller_manager/doc/userdoc.html), should be configured with real-time thread capabilities for achieving low jitter.

### Create a realtime user group
Create a dedicated user group and add your account to it:
```bash
sudo addgroup realtime
sudo usermod -a -G realtime $(whoami)
```

### Grant Real-Time Scheduling and Memory Lock Limits
Edit `/etc/security/limits.conf` and add the following lines:
```bash
@realtime   soft    rtprio          99
@realtime   hard    rtprio          99
@realtime   soft    priority        99
@realtime   hard    priority        99
@realtime   soft    memlock         unlimited
@realtime   hard    memlock         unlimited
```

{{< alert "circle-info" >}}
Log out and log back in for these changes to take effect.
{{< /alert >}}

Verify the changes by confirming the RT priority and memory lock limits:
```bash
ulimit -r   # maximum RT priority
ulimit -l   # memory lock limit
```



### Testing and Verification
[`cyclictest`](https://wiki.linuxfoundation.org/realtime/documentation/howto/tools/cyclictest/start) is a common tool for testing and verifying real-time kernel performance. In a nutshell, The `cyclictest` terminal utility will create a periodic thread of configurable priority and frequency, analyze its' latency, and report back with the results. 

{{< alert "circle-info" >}}
To note, because of the nature of testing *latency*, tests conducted over only a few seconds (or minutes) will yield **unmeaningful results**. Instead, seek to perform the test over at least a few hours.
{{< /alert >}}

### CPU Core Isolation
A real-time application can further reduce latency by changing it's **CPU Affinity** to an **isolated CPU core**. More information can be found here:
- [An informative and amusing blog post on pinning and isolating CPU cores](https://manuel.bernhardt.io/posts/2023-11-16-core-pinning/)
- [Setting the Processor Affinity of a Process](https://www.baeldung.com/linux/process-set-processor-affinity)
- [`sched_setaffinity()`: Setting affinity in C apps](https://linux.die.net/man/2/sched_setaffinity)