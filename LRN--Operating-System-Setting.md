********O/S Settings********

**1) Access Time:**

|Most file systems maintain a metadata like last time file was accessed. This may be useful for some applications however in terms of database, writing an access time every time data is fetched impacts negatively to the performance and throughput. We can prevent this by disabling this. |
| :-----   |

To disable the writing of access times, you need to mount the file systems with noatime option. To mount an already mounted file system with noatime option, do the following.

| Mount /mountpoint -o remount, noatime |
| :-----   |

**2) Transparent Huge Page:**

| This setting is enabled by default and may cause memory allocation delays during runtime. So to avoid performance issue MongoDB recommends to disable Transparent Huge Page setting on the server. |
| :-----   |

How to disable?

|to disable Transparent HugePages is to add "transparent_hugepage=never" to the kernel boot line in the "/etc/grub.conf" file.|
| :-----   |

**3) Swap Memory:**

| Swap space in Linux is used when the amount of physical memory (RAM) is full. If the system needs more memory resources and the RAM is full, inactive pages in memory are moved to the swap space |
| :-----   |

How to add swap memory?

|"sudo dd if=/dev/zero of=/swapfile bs=1024 count=512k(assuming /  partition has enough space)
mkswap  /swapfile
chmod 600 /swapfile
swapon /swapfile" |
| :-----   |

**4) Dirty Page ratio:** This is set to optimal value i.e. between 5 – 15

|Any file is opened initially gets saved into cache. This page is called as a dirty page as it is not saved to disk.
The “dirty_ratio” is the percentage of total system memory that can hold dirty pages. The default on most Linux hosts is between 20-30%. When you exceed the limit the dirty pages are committed to disk, creating a small pause. To avoid this hard pause there is a second ratio: “dirty_background_ratio” (default 10-15%) which tells the kernel to start flushing dirty pages to disk in the background without any pause.
20-30% is a good general default for “dirty_ratio”, but on large-memory database servers this can be a lot of memory.|
| :-----   |

You can set this by adding the following lines to “/etc/sysctl.conf”:

| vm.dirty_ratio = 15
vm.dirty_background_ratio = 5 |
| :-----   |


**5) Swapiness:**

| “Swappiness” is a Linux kernel setting that influences the behavior of the Virtual Memory manager when it needs to allocate a swap, ranging from 0-100. A setting of “0” tells the kernel to swap only to avoid out-of-memory problems. A setting of 100 tells it to swap aggressively to disk. The Linux default is usually 60, which is not ideal for database usage.
Recommended setting is 1.|
| :-----   |

How to set?

|Open /etc/Sysctl.conf
Set vm.swapiness = 1|
| :-----   |

**6) ULimit:**

| Most UNIX-like operating systems, including Linux and macOS, provide ways to limit and control the usage of system resources such as threads, files, and network connections on a per-process and per-user basis. These “ulimits” prevent single users from using too many system resources. Sometimes, these limits have low default values that can cause a number of issues in the normal MongoDB operation.


echo "ulimit -n 10240">> /etc/bashrc |
| :-----   |



