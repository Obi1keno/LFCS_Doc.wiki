# --- Boot process ---  
**Boot process** :  
1. **Power ON**  
1. **BIOS**  
1. **Master Boot Record**(_MBR_)  
1. **Boot loader**(_GRUB_)  
1. **Kernel**(_Linux_)  
1. **Intial Ram Disk**(_**initramfs** image which contains programs and bins for mounting root fs, locating devices,providing kernel functionality, check errors, etc. _)  
1. **`/sbin/init`** (_Parent process, **`systemd`**_)  
1. **shell**  
1. **XWindows system.** 

# --- MAN ---  

| man page | description                                                                                                   |
|----------|---------------------------------------------------------------------------------------------------------------|
| **man 1**    | **user programs** manual pages (most used by user).                                                               |
| **man 2**    | **system calls** (request for kernel to do actions).                                                              |
| **man 3**    | **program library routines** that are **not direct call to Kernel**.                                                  |
| **man 4**    | **special files**, **related driver functions** and **networking support** (include devices in **/dev** & **network interfaces**. |
| **man 5**    | **file format**, the format of many data files, including : include files, program output files and system files. |
| **man 6**    | **game**, demo and generally **trivial programs**.                                                                    |
| **man 7**    | **Miscellaneous** manual pages that are **difficult to classify**.                                                    |
| **man 8**    | **System administration programs** used by the sysadmin for system operation and maintenance.                     |

# --- Files And Directories ---  
**Linux files** : everything in linux is a file.  
**Shareable vs Non Shareable** : can or cannot be shared with differents hosts (_Home directory can be shared, Lock files cannot be_).  
**Variable vs Static** : Log files are variable, binaries are static files.  
**File permissions** :  
* **s** : execute bite (see bellow)
* **u** : owner of the file.
* **g** : groups where owner belongs.
* **o** : other or rest of the world accessing the system.
* **0** = ---
* **1** = --x
* **2** = -w-
* **3** = -wx
* **4** = r-
* **5** = r-x
* **6** = rw-
* **7** = rwx  

**`setuid`**: `s` execute bit to execute a bin as an elevated user when needed (_eg : `passwrd` - to change pw_). 

# --- Linux Filesystem Hierarchy Standard : FHS ---  
**`/bin` -> `/usr/bin`** : common non essential binaries, executable programs and scripts, used by user and sysadmin(_`awk`, `mkdir`, `vi`_).  
**`/sbin` -> `/usr/sbin `**: essential binaries for booting, restoring, recovering or reparing, used by sysadmin(_`fdisk`, `getty`, `halt`, `ifconfig`, `init`, `mkfs`, `reboot`_).  
**`/lib` -> `/usr/lib`** : libraries needed to executes binaries, important for boot and running.  
**`/lib64` -> `/usr/lib64`** : 64bits libraries.  
**Kernel modules**: stored under `/lib/modules/xyz` = code that can be loaded or unloaded w/ reboot.  
**PAM** : (_Pluggable Authentification Modules_), stored in `/lib/security`, used for dynamic authentification support for apps and services.  
**`/boot`** : all data needed for system to boot before executing _usermode_, **vmlinuz** (_compressed linux kernel_) 1..n + **initramfs** (_intial ram filesystem_) 1..n.  
**`/dev`** : contains devise nodes, a special device files that represent devices built into or connected to the system (_essential for system running, byte stream, I/O devices, etc_), execluding **network devices**. can be a real FS a **virtual speudo filesystem** (_memory only_) or middle point (_Linux devtmpsfs_).  
**`udev`** : (_userspace /dev) its a **daemon**(_proc_) in modern linux, udev mount automatically removable media under /media.  
**`/proc`** : **mount point** for pseudo-filesystem (_only in RAM_), each process have a sub directory here with info like resource or history (_empty on non running system, contains one line_), also give info about hardware, system and interface.  
**`/sys`** : **mount point** for system pseudo-filesystem (_only in RAM_), used to gather info about system and can modify its behavior while running (_contains one line_).  
**Pseudo file system**: **`/proc`** **`/dev`** **`/sys`** - resides only in memory (_fake fs_) - dynamically generated files when accessed.  
**`/run`** : Pseudo-filesystem (_Only in RAM_) with a **tmpfs ramdisk** like **`/dev/shm`**, Store "transient files" that contain runtime info which may be written on early system startup.  
**`/etc`** : machine local configuration files and some startup scripts.  
**`/home`** : users home directories.  
**`/root`** : root user home directory.  
**`/media`** : mount FS or removable media (_USB, CD_).  
**`/mnt`** : used my sysadmin to mount temporary FS or shares (_NFS, SAMBA, CIFS or AFS_).  
**`/opt`** : program files , for software packages like skype (_`/opt/skype/bin`, `/opt/skype/man`_).  
**`/srv`** : should normally be used for serving files (**_www, ftp, rsync_**) but rarely used.  
**`/tmp`** : temporary files.  
**`/usr`** : _"Secondary Hierarchy"_, not needed for booting, need to reside on different partition than **`/`**.  
**`/var`** : variable or volatile data that change a lot (_like **logs**_).  

# --- Partition, filesystem, Mount and umount ---  
**Partition** : logical part of the disk. (_Windows : **`disk1`**, Linux : **`/dev/sda1`**_).  
**FileSystem** : method of storing and finding files. (_Windows : **NTFS/FAT**, Linux : **EXT3,EXT4,XFS.**_).  
**Mounting parameters** : For windows, drive letters **`C:`**, **`D:`**, for Linux mount point **`/`**, **`/usr`**.  
**Mount points** : each FileSystem is mounted on a mount point usualy an empty directory (_on a hard disk partition_), example : **`/dev/sda`** -> **`/dev/sda1`** (_device node_) => **`/boot`** (_mount point_), -> **`/dev/sda2`** => **`/`**, -> **`/dev/sda3`** => **`/home`**.  
**Base folder where OS is stored** : Windows : **`C`**: , Linux : **`/`**.  
**UUID**: identifier for block devices (_**`/dev/sdaX`**_), you can generate one by using **`cat /proc/sys/kernel/random/uuid`** or using the library **libuuid* used by **`uuidgen`**.  
**`mount` output** :  
**`$ /dev/mapper/centos-root on / type xfs (rw,relatime,seclabel,attr2,inode64,noquota)`**  
**`$ proc on /proc type proc (rw,nosuid,nodev,noexec,relatime)`**  
**form of output** :  
**`$ fs_spec on fs_file type fs_vfstype (_fs_mntopts_)  `**  
**fs_spec** : **Block device* or remote filesystem to be mounted (_**device node**/location_).  
**fs_file** : **mount point** for the filesystem.  
**fs_vfstyp** : **type of the filesystem** (_list of filesystems : **`cat /proc/filesystems`**_).  
**fs_mtopts** : **mount options** associated with the filesystem (_rw,relatime,...etc., List of options can be found on **`man mount`**_).  

# --- GZIP XZ BZIP2 ---  
** Which one to use ? ** : If you are interactively compressing files on the fly then you may want to do this quickly with gzip -6 (default compression level) or xz -1, however if you’re configuring log rotation which will run automatically over night during a low resource usage period then it may be acceptable to use more CPU resources with xz -9 to save the greatest amount of space possible. For instance kernel.org compress the Linux kernel with xz, in this case spending extra time to compress the file well once makes sense when it will be downloaded and decompressed thousands of times resulting in bandwidth savings yet still decent decompression speeds.  

# --- NFS ---  
**NFS(_Network FileSystem_)** : is a shared filesystem through network to stock/store data (_others shared fs : **SAMBA**_).  
**Example of `/etc/exports`** :  
**`/root/sharethis *.omarbistami.com (rw)`**  
**`/home/student/project *.classroom.com (rwe)`**  

# --- Libraries ---  
**Static Lib**: locked at compile time (_part of the bin_) and do not change -> **+execution speed time.**  
**Dynamic Lib**: loaded at run time  (_**DLL** in win_), **can be modified without recompiling** the bin using them.  

# --- SHELL --- #
**SHELL** : is a command line interpreter **CLI**, which provides a command line user interface fo **UNIX-like OS**, it is both an **interactive command language** and a **scripting language**.  
**Shell types** :   
* **Bourne shell** : **`$`** is the default prompt, sub categories (_Bourne shell **`/bin/sh`** (**`sh`**), Korn shell (**`ksh`**), Bourne again shell(**`bash`**), POSIX shell (**`sh`**)_), immediate execution but slow .  
* **C shell** : **`%`** is the default prompt, a bit slower to start execution, but fast execution.

**BASH** : command processor that combines the features of **CSH**, **KSH** and **SH**.  
**Interactive Shell vs Non-Interactive Shell** :  
* **Interactive Shell** : user interact with shell(_typical bash prompt_), execution of **`/etc/profile`** and **`/etc/bashrc`**.  
* **Non-Interactive Shel** : user can not interact with the shell (_**script**, or **remote command** like **`ssh`**_), execution of **`/etc/bashrc`** only.  

# --- COMMAND --- #  
**command executed**, can be :  

* **Compiled apps** : **`rm`** , **`ls`** , **`df`** , **`vi`** , **`gzip`**.  
* **Built in bash command** : **`cd`** , **`pwd`** , **`echo`** , **`read`** , **`logout`** , **`printf`** , **`let`** , **`ulimit`**.  
* **Shell script, or other scripts (such as perl, python)** : **`*.pl`** , **`*.py`**.  

# --- SHELL SCRIPTING --- #  

**shell script parameters** : 

* **`$0`** : script name (**basename**).
* **`$1`**,**`$2`**,**`$3`** to **`$9`** : parameters entered by user (from 1 to 9). 
* **`$*`** : all parameters. **_but do not wrap each individual argument in quotes** `script.sh a b c d` => "a b c d".
* **`$@`** : all parameters. **_wrap each individual argument in quotes_** `script.sh a b c d` => "a" "b" "c" "d".
* **`$#`** : number of arguments passed in (**count**)

# --- Users and groups --- #  
**UID** : User ID.  
**GID** : Group ID.  
**Users conf file** : **`/etc/passwd`**  
**Groups conf file** : **`/etc/group`** , default groupe is called **primary group**.  
**`/etc/profile`** : set system wide environmental variables on users shells (_initial **PATH**, **umask** or **PS1**_) and startup programs for login setup, also execute all scripts inside **`/etc/profile.d/*.sh`** (_system wide version **`.bash_profile`**_).  
**`/etc/bashrc`** : system wide functions and aliases (_system wide version **`.bashrc`**_).  
**In UBUNTU** : **`/etc/profile`**  calls **`/etc/bashrc`** directly.  
**Creation of user** :  
**`useradd obistami`**
1. creation of home directory : `/home/obistami`
1. copy of basic files from `/etc/skel` to : `/home/obistami`
1. add entry to **`/etc/passwd`** : `obistami:x:1000:1000::/home/obistami:/bin/bash`  

**first login** : Reading of **`/etc/profile`**, then following file search if existed (in order):  
1. **`~/.bash_profile`**  
1. **`~/.bash_login`**  
1. **`~/.profile`**  

**Creating a new shell terminal** : do not perform a full system first login, only **`~/.bashrc`** (_included in **`~/.bash_profile`** in Ubuntu, OpenSuSe and CentOS_)

# --- Processes ---  
**`[kworker/0:0H]`** : **[]** Kernel process.  
**`init` or `systemd`** : Process N° 1, ancestor of all processes expect the kernel ones.  
**`[kthreadd]`** : **PID=2**, adopter process for all **zombie child** processes.  
**Scheduler** : controls processes (_give the rights to run, etc._).  
**Context switch**: switch of cpu from one process or thread to another managed by kernel.  
**Process state**: run - sleeping/waiting - stoped - zombie.  
**Kernel processes/threads** : created by kernel, 2 types : **internal**(_ maintenance such as flushing buffers, balancing load, etc_); **external**(_runs in user space like normal apps_) , **example : `kthreadd`**, migration (_moving threads from CPU to another, I/O to disk_).  
**Interactive processes** : started by user at **CLI** or **GUI**, example : **`bash`, `firefox`, `top`.**  
**Batch processes** : automatic processes that are scheduled, example : **`crontab`, `updatedb`.**  
**Daemons** : server process that runs continuously, started by user or during system startup, waits for user or system to call them, example : **`httpd`, `sshd`**.  
**Threads** : light weight processes, tasks that run under a main process sharing memory and ressource (_same **PID** but differents **TID** : process ID internally_), example : **Firefox, gnome**.  
**file descriptors**: table created and updated when files are opened , contains INT values (_Process table for files opened by procs_).  
**Real time priority** : can be assigned to time-sensitive tasks.  
**Hard real time** : making sure a job is completed within a time window.  
**Load average** : average of load number for a given time, include (_Proc running on CPU, runnable in queue and sleeping waiting I/O_).  
**Load average example** : **`0.41, 0.12, 0.08`**  
\-\>              **0.41** for **last 1 minute 41%** of system utilized.  
\-\>              **0.12** for **last 5 minutes 12%** of system utilized.  
\-\>              **0.08** for **last 15 minutes 8%** of system utilized.  
\-\>              if **quad CPU : 4.00** => **100% of each CPU utilize**d at the last minute.  
# --- PS ---  
**BSD** : **`$ ps aux`** : **`vsz`** : process virtual memory in **kb**, **`rss`** : resident set size (_non-swapped physical memory a task is usingin kb_), **`stat`** : state of process (_**S**leeping, **R**unning_), **`<`** : High priority, N : Low priority, **`L`** : page locked in memory, **`s`** : session leader, **`l`** : multithreaded, **`+`** : forground process group.  
# --- TOP ---  
**First line** : uptime, users, load average.  
**Second line** : Total number of proc, running proce, sleeping, stopped, zombie.  
**Third line** : CPU Time dvided by : **`us`**(_users_), **`sy`**(_kernel_), **`ni`**(_niceness - low priority_), **`id`**(_idle - low if load average is high_), **`wa`**(_waiting for I/O_), **`hi`**(_hardware_), **`st`**(_vs software_), **`st`**(_steal time for virtual machine_).  
**forth line** : physical memory (_**RAM**_), **total, free, used, buff/cache.**  
**Fifth line** : swapped memory (_**SWAP**_), **total, free, used, available memory.**  
**Process list** : **`PID`**, **`User`**, **`PR`**(_priority_), **`NC`**(_nice value_), **`VIRT`**(_virtual memory_), **`RES`**(_physical memory_), **`SHR`**(_shared memory_), **`S`**(_Status: Running,Sleeping,etc._), **`%CPU`**(_CPU usage_), **`%MEM`**(_Memory usage_), **`TIME`**(_execution time_),**`COMMAND`**(_command executed_).  
**`m`** : (_Interactive key_) Memory info.  
**`A`** : (_Interactive key_) sort/**list by ressource consumers** (_top cpu user, top ram user, etc._).  
**`r`** : (_Interactive key_) renice a **PID**.  
**`k`** : kill a process.  
**`Shift + m`** : sort by memory usage.  
# --- Crontab ---  
**MIN** : minutes from **0 to 59**.  
**HOUR** : hours from **0 to 23**.  
**DOM** : day of the month from **1 to 31**.  
**MON** : months from **1 to 12**.  
**DOW** : Day of the week from **0 to 6 (_0 = sunday_)**.  
**CMD** : command to be executed.  
# --- Execution mode ---  
**execution mode**: **user mode**(_isolated own memory space including root user_) and **kernel mode** (_system calls full access to cpu & hardwares_).  
**Shell commands**: some cmd are **built into shell** (_do not need load, fork or exec_) like **`echo`**, **`kill`**, **`etc`**.  
# --- Network ---  
**Socket descriptors**: same as file descriptors for network socket.  
# --- System info ---  
**System core files**: if a prog is **terminated abnormally** a **core file with a memory image** is created and stored. (_in **`/var/crash`**, **`/var/cache/abrt`**, etc._).  
**System V IPC**: **Inter Process Communication** (_Shared Memory, Semaphores and message queue_).  
# --- Hard and Soft links ---  
**inode** : **index node**, is a data structure that describes a filesystem object (_file or directory_), storing the attributes (_permission, file owner_) and disk block location of the object.  
**Hard link (_same inode_)** : additional name for files only, allowing to access a file from a different directory.  
**Soft link (_different inode_)**: also **called SymLink**, is a special file pointing to another file, directory or a remote share like NFS (_shortcut_), deleting the file break the symlink.  
# --- Standard file streams/Descriptors ---  
**`stdin`** : standard input (_**0**_) , example : **keyboard**.  
**`stdout`** : standard output (_**1**_), example : **terminal**.  
**`stderr`** : standard error (_**2**_), example : **log file**.  
# ---  Wildcards and matching file names ---  
**`?`** : matchs any signle character.  
**`*`** : matchs a string of characters.  
**`[abc]`** : matchs occurence of "a", "b" or "f".  
**`[!abc]`** : matchs occurence not in "a", "b" or "f".  
# --- Regular expression ---  
* **`.`** : match any single char.  
* **`a|z`** : match 'a' OR 'z'.  
* **`$`** : match end of String.  
* **`*`** : match preceding item O or N time.  

**Example** : **_"The quick brown fox jumped over the lazy dog"_**

* **`a..`** : **azy** ('a' and two chars).
* **`b.|j.`** : **br** or **ju** ('b' and one char or 'j' and one char).
* **`..$`** : **og** (2 char before the end of the line).
* **`L.*`** : **lazy dog** (from 'L' to the end of the line).
* **`L.y`** : **lazy** (from 'l' to 'y').
* **`the.*`** : **The quick brown fox jumped over the lazy dog** (whole sentence).


# --- Package management ---  
**Type of package**:  
\- **Binary**(_files ready for deployement, architecture dependent, compiled for each sys_)  
\- **source**(_used to generate bin , used for multi architecture_).  
**package management systems**: **low**(_**`rpm`**_), **high**(_**`yum`**, **`dnf`**, **`zypper`**_) for **RHEL**, **Centos**| **low** (_**`dpkg`**_), **high**(_**`apt-get`**, **`apt-cache`**_).  
# --- RPM : RedHat Package Manager ---  
**rpm naming format**:  
1. **binary** : **`<name>-<version>-<release>.<distros>.<architecture>.rpm`**  
**eg :** **`sed-4.2.1-10.el6.x86_64.rpm`**  
1. **source** : **`<name>-<version>-<release>.<distros>.rpm`**  
**eg :** **`sed-4.2.1-10.el6.src.rpm`**  

**`/var/lib/rpm`** : dir that holds **rpm database files** (_berkley db hash files_) overriden by **`--dbpath`**.  
**`rpmrc`** : file to specify default settings for RPM, overrriden by **`--rcfile`**.  
**rpm installation tasks** :  
1. dependecies check  
1. Conflict Check  
1. exec cmd requiered before install  
1. deals with Conf files  
1. unpack and install files (_w/ permissions, etc._)  
1. execute cmd after install  
1. update RPM database.    

**Upgrading kernel** : Install new version of Kernel needs reboot, do not use **`-U`** when installing or current kernel will be lost and you can't rollback to old kernel. (_use **`-ivh`**_).  
# --- YUM : Yellow Dog Updater Modified ---  
**Repositroy config files** : are kept in **`/etc/yum.repos.d/`** & have a **`.repo`** extension.  
**Repository file example** :  
                        **`[repo-name]  `**  
                        **`name=Description of the repos  `**  
                        **`baseurl=http://somesystem.com/path/torepo  `**  
                        **`enabled=1  `**  
                        **`gpgcheck=1 #integrity checking should alwayz be 1  `**    

**Conf files** : if a package has it conf file updated , the old one will be renamed : **`conf_file.rpmsave`** , if old conf file can still work after update, the new one will be : **`conf_file.rpmnew`**.  
# --- DNF : Dannified YUM ---  
**`dnf`** : Next generation replacement for yum, it has **better memory usage and improve yum iterative dependency** resolution.  

# --- Network ---
**IP v4** : 

| Octet (1 byte) | Octet 1                 | Octet 2    | Octet 3    | Octet 4 |
|----------------|-------------------------|------------|------------|---------|
| Class A        |        Network ID       |   Host ID  |   Host ID  | Host ID |
| Class B        |        Network ID       | Network ID |   Host ID  | Host ID |
| Class C        |        Network ID       | Network ID | Network ID | Host ID |
| Class D        |        Multicast        |            |            |         |
| Class E        | Reserved for future use |            |            |         |  

**Class A** : **(_1.0.0.0 to 127.255.255.255_)** used in network with large number of host.  
**Class B** : **(_128.0.0.0 to 191.255.255.255_)** support 65536.  
**Class C** : **(_192.0.0.0 to 223.255.255.255_)** used for more network but fewer hosts.  

**IP Allocation** : Static IP (manually), Dynamic IP(DHCP).  
**Name resolution** : convert IP to name (**`hostname`**).  
**Network Interface Card** : **(_NIC_)**, process **connection channel** between a **device* and a **network**.
**Route** : a Network requires connection to many **nodes** **(_routers_)** using **routing tables** containing addresses of each node.  
**IP Routing protocols** : Enable routers to build a **forwarding table** to correlates final destination.




