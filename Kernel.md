Welcome to the SEBC wiki!

Family	Parameter	Recommended value for BigData	Default for kernel 3.10 (RH7/Centos7)	Description
fs	fs.file-max	3221236	1610618	maximum File Descriptors (FD) enforced on a kernel level, which cannot be surpassed by all processes without increasing. The ulimit (nofilein /etc/limits.conf) is enforced on a process level, which can be less than the file-max.
kernel	kernel.pid_max	default	32768	value at which PIDs wrap around (i.e., the value in this file is one greater than the maximum PID).
kernel	kernel.msgmax	default except if HDFS centralised cache is activated	8192	maximum allowable size of any single message in a System V IPC message queue, in bytes. msgmax must be no larger than msgmnb (the size of the queue)
kernel	kernel.msgmnb	default except if HDFS centralised cache is activated	16384	maximum allowable total combined size of all messages queued in a single System V IPC message queue at one time, in bytes
kernel	kernel.shmall	default	1,84467E+19	total amount of shared memory pages that can be used system wide. Hence, SHMALL should always be at least ceil(shmmax/PAGESIZE). PAGESIZE usually defaults to 4kB
kernel	kernel.shmmax	default	1,84467E+19	maximum size in bytes of a single shared memory segment that a Linux process can allocate in its virtual address space
kernel	kernel.threads-max	leave default for performances 
(or reduce to 50000 for security especially for SolR and ELK)	126927	maximum number of threads allocatable
net.core	net.core.busy_poll	default	0	
number of microseconds to wait for packets on the device queue for socket pool and select

Busy polling helps reduce latency in the network receive path by allowing socket layer code to poll the receive queue of a network device, and disabling network interrupts. This removes delays caused by the interrupt and the resultant context switch. 
However, it also increases CPU utilization. Busy polling also prevents the CPU from sleeping, which can incur additional power consumption.

net.core	net.core.default_qdisc	default	pfifo_fast	default queuing mechanism for Linux networking
net.core	net.core.netdev_budget	default	300	number of packets captured during troubleshooting
net.core	net.core.netdev_max_backlog	300000	1000	maximum number of packets in the global input queue
net.core	net.core.optmem_max	default	20480	maximum length of ancillary data and user control data like the iovecs per socket
net.core	net.core.rmem_default	8388608	212992	default setting in bytes of the socket receive buffer
net.core	net.core.rmem_max	134217728	212992	maximum socket receive buffer size in bytes which a user may set by using the SO_RCVBUF socket option
net.core	net.core.somaxconn	65536	128	maximum listen queue backlog 
MUST be greater than /proc/sys/net/ipv4/tcp_max_syn_backlog
net.core	net.core.wmem_default	8388608	212992	default setting in bytes of the socket send buffer
net.core	net.core.wmem_max	134217728	212992	maximum socket send buffer size in bytes which a user may set by using the SO_SNDBUF socket option
net.ipv4	net.ipv4.tcp_base_mss	default	512	initial value of search_low to be used by the packetization layer Path MTU discovery (MTU probing). 
If MTU probing is enabled, this is the initial MSS used by the connection
net.ipv4	net.ipv4.tcp_congestion_control	default	reno	congestion control algorithm available to unprivileged processes (see the description of the TCP_CONGESTION socket option). 
This value is one choosen in The list is a subset of those listed in tcp_allowed_congestion_control itsleft a picking in tcp_available_congestion_control. 
The default value for this list is "reno" plus the default setting of tcp_congestion_control
net.ipv4	net.ipv4.ip_local_port_range	1025 65535	32768 60999	minimum and maximum port a networking connection can use as its source (local) port.
net.ipv4	net.ipv4.tcp_dsack	0 for security 
(or prefer default --1-- if reliable network for better performances see also net.ipv4.tcp_sack)	1	enable RFC 2883 TCP Duplicate SACK support
net.ipv4	net.ipv4.tcp_fastopen	default	0	TFO is an extension to the TCP protocol which allows connections to be started during the handshake, by allowing data in the payload of a TCP-SYN packet and hence triggering an immediate response from the server. 
However, TFO is only possible after a normal, initial handshake has been performed. In other words, the TFO extension provides means by which a sender and receiver can save some data about each other, and recognize each other historically based on a TFO cookie.
net.ipv4	net.ipv4.tcp_fin_timeout	15	60	how many seconds to wait for a final FIN packet before the socket is forcibly closed 
This is strictly a violation of the TCP specification, but required to prevent denial-of-service attacks
net.ipv4	net.ipv4.tcp_fack	default	1	enable TCP Forward Acknowledgement support
net.ipv4	net.ipv4.tcp_frto	default	0	enable F-RTO, an enhanced recovery algorithm for TCP retransmission timeouts (RTOs). It is particularly beneficial in wireless environments where packet loss is typically due to random radio interference rather than intermediate router congestion. See RFC 4138 for more details. 
Possible values: 
0 Disabled 
1 The basic version F-RTO algorithm is enabled 
2 Enable SACK-enhanced F-RTO if flow uses SACK. The basic version can be used also when SACK is in use though in that case scenario(s) exists where F-RTO interacts badly with the packet counting of the SACK-enabled TCP flow
net.ipv4	net.ipv4.tcp_keepalive_intvl	30	75	number of seconds between TCP keep-alive probes.
net.ipv4	net.ipv4.tcp_keepalive_probe	default	9	maximum number of TCP keep-alive probes to send before giving up and killing the connection if no response is obtained from the other end
net.ipv4	net.ipv4.tcp_keepalive_time	default	7200	number of seconds a connection needs to be idle before TCP begins sending out keep-alive probes. 
Keep-alives are sent only when the SO_KEEPALIVE socket option is enabled. 
An idle connection is terminated after approximately an additional 11 minutes (9 probes an interval of 75 seconds apart) when keep-alive is enabled. 
Note that underlying connection tracking mechanisms and application timeouts may be much shorter.
net.ipv4	net.ipv4.tcp_low_latency	
default

except if latency prevails on throughput (for some extreme use case on SolR, Elastic, C* and HBASE)

0	If enabled, the TCP stack makes decisions that prefer lower latency as opposed to higher throughput. 
It this option is disabled, then higher throughput is preferred. 
An example of an application where this default should be changed would be a Beowulf compute cluster.
net.ipv4	net.ipv4.tcp_max_syn_backlog	65535	
128 (if RAM <=32MB)

256

1024 (if RAM>=128MB)

maximum number of queued connection requests which have still not received an acknowledgement from the connecting client. 
If this number is exceeded, the kernel will begin dropping requests. 
net.ipv4	net.ipv4.tcp_mem	
for server having RAM >= 190GB

low: 5683185 (21GB)

pressure: 7577580 (28GB)

high: 11366370 (43GB)

computed at boot based on RAM

default for server having 16GB RAM:

low: 378879 (1.45GB)

pressure: 505172 (1.9GB)

high: 757758 (2.9GB)

Vector of 3 integers: [low, pressure, high]. 
These bounds, measured in units of the system page size (usually 4kB), are used by TCP to track its memory usage. 
Defaults are calculated at boot time from the amount of available memory. 
low: TCP doesn't regulate its memory allocation when the number of pages it has allocated globally is below this number. 
pressure: When the amount of memory allocated by TCP exceeds this number of pages, TCP moderates its memory consumption. This memory pressure state is exited once the number of pages allocated falls below the low mark. 
high: maximum number of pages, globally, that TCP will allocate. This value overrides any other limits imposed by the kernel.
net.ipv4	net.ipv4.tcp_moderate_rcvbuf	default	1	If enabled (default), TCP performs receive buffer auto-tuning, attempting to automatically size the buffer (no greater than net.ipv4.tcp_rmem[default]) to match the size required by the path for full throughput.
net.ipv4	net.ipv4.tcp_mtu_probing	default	0	controls TCP Packetization-Layer Path MTU Discovery. 
Possible values: 
0 Disabled 
1 Disabled by default, enabled when an ICMP black hole detected 
2 Always enabled, use initial MSS of tcp_base_mss.
net.ipv4	net.ipv4.tcp_no_metrics_save	default	0	By default, TCP saves various connection metrics in the route cache when the connection closes, so that connections established in the near future can use these to set initial conditions. 
Usually, this increases overall performance, but it may sometimes cause performance degradation. 
If tcp_no_metrics_save is enabled, TCP will not cache metrics on closing connections.
net.ipv4	net.ipv4.tcp_retries2	default	15	maximum number of times a TCP packet is retransmitted in established state before giving up. Default value (15) corresponds to a duration of approximately between 13 to 30 minutes, depending on the retransmission timeout. 
The RFC 1122 specified minimum limit of 100 seconds is typically deemed too short.
net.ipv4	net.ipv4.tcp_rfc1337	default	0	Enable TCP behavior conformant with RFC 1337. 
When disabled, if a RST is received in TIME_WAIT state, we close the socket immediately without waiting for the end of the TIME_WAIT period.
net.ipv4	net.ipv4.tcp_rmem	
need to get computed defaults for 190/256GB to decide 

best practice consistent with other parameters : 

min 4096 (4kB)

default 277750 (270kB)

max 134217728 (128MB)

computed at boot based on RAM using

min default: PAGESIZE (usually 4kB)

max default: max(87380, min(4MB, net.ipv4.tcp_mem[low]*PAGESIZE /128)) (usually 4MB)


default for 16GB RAM server:

min 4096 (4kB)

default 16384 (16kB)

max 4194304 (4MB)

vector of 3 integers: [min, default, max]. 
These parameters are used by TCP to regulate receive buffer sizes (in bytes). TCP dynamically adjusts the size of the receive buffer from the defaults listed below, in the range of these values, depending on memory available in the system. 
min: minimum size of the receive buffer used by each TCP socket. The default value is the system page size. This value is used to ensure that in memory pressure mode, allocations below this size will still succeed. This is not used to bound the size of the receive buffer declared using SO_RCVBUF on a socket. 
default: the default size of the receive buffer for a TCP socket. This value overwrites the initial default buffer size from the generic global net.core.rmem_default defined for all protocols. If larger receive buffer sizes are desired, this value should be increased (to affect all sockets). To employ large TCP windows, the net.ipv4.tcp_window_scalingmust be enabled (default). 
max: the maximum size of the receive buffer used by each TCP socket. This value does not override the global net.core.rmem_max. This is not used to limit the size of the receive buffer declared using SO_RCVBUF on a socket.
net.ipv4	net.ipv4.tcp_sack	0 for security 
(or leave default --1-- if network is reliable for better performances; 
see also net.ipv4.tcp_dsack)	1	Enable RFC 2018 TCP Selective Acknowledgements
net.ipv4	net.ipv4.tcp_slow_start_after_idle	default	1	If enabled, provide RFC 2861 behavior and time out the congestion window after an idle period. 
An idle period is defined as the current RTO (retransmission timeout). 
If disabled, the congestion window will not be timed out after an idle period.
net.ipv4	net.ipv4.tcp_synack_retries	default	5	maximum number of times a SYN/ACK segment for a passive TCP connection will be retransmitted. 
This number should not be higher than 255.
net.ipv4	net.ipv4.tcp_syncookies	default	0	
Enable TCP syncookies. 
The kernel must be compiled with CONFIG_SYN_COOKIES. Send out syncookies when the syn backlog queue of a socket overflows. 
The syncookies feature attempts to protect a socket from a SYN flood attack.

This should be used as a last resort, if at all. This is a violation of the TCP protocol, and conflicts with other areas of TCP such as TCP extensions. It can cause problems for clients and relays. 
It is not recommended as a tuning mechanism for heavily loaded servers to help with over-loaded or misconfigured conditions. For recommended alternatives see tcp_max_syn_backlog, tcp_synack_retries, and tcp_abort_on_overflow.

net.ipv4	net.ipv4.tcp_timestamps	default	1	Enable RFC 1323 TCP timestamps.
net.ipv4	net.ipv4.tcp_tw_recycle	default	0	Enable fast recycling of TIME_WAIT sockets. 
Enabling this option is not recommended since this causes problems when working with NAT (Network Address Translation).
net.ipv4	net.ipv4.tcp_tw_reuse	1	0	Allow to reuse TIME_WAIT sockets for new connections when it is safe from protocol viewpoint. 
It should not be changed without advice/request of technical experts.
net.ipv4	net.ipv4.tcp_window_scaling	default	1	Enable RFC 1323 TCP window scaling. This feature allows the use of a large window (> 64K) on a TCP connection, should the other end support it. 
Normally, the 16 bit window length field in the TCP header limits the window size to less than 64K bytes. 
If larger windows are desired, applications can increase the size of their socket buffers and the window scaling option will be employed. 
If tcp_window_scaling is disabled, TCP will not negotiate the use of window scaling with the other end during connection setup.
net.ipv4	net.ipv4.tcp_wmem	
need to get computed defaults for 190/256GB to decide 

best practice consistent with other parameters : 
min 4096 (4kB)

default 277750 (270kB)

max 134217728 (128MB)

computed at boot based on RAM

min default: 4096 (4kB)

default default: 16384 (16kB)

max default: max(65536, min(4MB,tcp_mem[low]*PAGE_SIZE/128)) (usually 4MB)

default for 16GB RAM server:

min 4096 (4kB)

default 16384 (16kB)

max 4194304 (4MB)

Vector of 3 integers: [min, default, max]. 
These parameters are used by TCP to regulate send buffer sizes (in bytes). TCP dynamically adjusts the size of the send buffer from the default values listed below, in the range of these values, depending on memory available. 
min: Minimum size of the send buffer used by each TCP socket. The default value is the system page size. (default 4KB) This value is used to ensure that in memory pressure mode, allocations below this size will still succeed. This is not used to bound the size of the send buffer declared using SO_SNDBUF on a socket. 
default: default size of the send buffer for a TCP socket. This value overwrites the initial default buffer size from the generic global /proc/sys/net/core/wmem_defaultdefined for all protocols. The default value is 16K bytes. If larger send buffer sizes are desired, this value should be increased (to affect all sockets). To employ large TCP windows, the /proc/sys/net/ipv4/tcp_window_scalingmust be set to a nonzero value (default). 
max: maximum size of the send buffer used by each TCP socket. This value does not override the value in /proc/sys/net/core/wmem_max. This is not used to limit the size of the send buffer declared using SO_SNDBUF on a socket.
net.ipv6	net.ipv6.conf.all.disable_ipv6	1	0	Disable IPv6 stack on all interfaces
net.ipv6	net.ipv6.conf.default.disable_ipv6	1	0	Disable IPv6 stack per default
net.ipv6	net.ipv6.conf.lo.disable_ipv6	1	0	Disable IPv6 stack on looback
vm	vm.dirty_background_ratio	leave default (10) 
or maybe 5 for security	10	percentage of total available memory that contains free pages and reclaimable pages, the number of pages at which the background kernelflusher threads will start writing out dirty data. 

The total available memory is not equal to total system memory 

Percentage of system memory that can be filled with “dirty” pages (memory pages that still need to be written to disk) before the pdflush/flush/kdmflush background processes kick in to write it to disk
vm	vm.dirty_ratio	leave default (30) 
or maybe 50 for performances	30	percentage of total available memory that contains free pages and reclaimable pages, the number of pages at which a process which is generating disk writes will itself start writing out dirty data. 

The total available memory is not equal to total system memory. 

Absolute maximum amount of system memory that can be filled with dirty pages before everything must get committed to disk. When the system gets to this point all new I/O blocks until dirty pages have been written to disk. This is often the source of long I/O pauses, but is a safeguard against too much data being cached unsafely in memory.
vm	vm.min_free_kbytes	2048	67584	force the Linux VM to keep a minimum number of kilobytes free. 
The VM uses this number to compute a watermark[WMARK_MIN] value for each lowmem zone in the system. 
Each lowmem zone gets a number of reserved free pages based proportionally on its size. 
Some minimal amount of memory is needed to satisfy PF_MEMALLOC allocations; if you set this to lower than 1024KB, your system will become subtly broken, and prone to deadlock under high loads. 
Setting this too high will OOM your machine instantly.
vm	vm.page-cluster	default	3	controls the number of pages up to which consecutive pages are read in from swap in a single attempt. This is the swap counterpart to page cache readahead. 
The mentioned consecutivity is not in terms of virtual/physical addresses, but consecutive on swap space - that means they were swapped out together. 
It is a logarithmic value - setting it to zero means "1 page", setting it to 1 means "2 pages", setting it to 2 means "4 pages", etc. 
Zero disables swap readahead completely. 
The default value is 3 (eight pages at a time). There may be some small benefits in tuning this to a different value if your workload is swap-intensive. 
Lower values mean lower latencies for initial faults, but at the same time extra faults and I/O delays for following faults if they would have been part of that consecutive pages readahead would have brought in.
vm	vm.swappiness	1	60	control is used to define how aggressive the kernel will swap memory pages. 
Higher values will increase aggressiveness, lower values decrease the amount of swap. 
A value of 0 instructs the kernel not to initiate swap until the amount of free and file-backed pages is less than the high water mark in a zone.
vm	vm.vfs_cache_pressure	default	100	Percentage value controls the tendency of the kernel to reclaim the memory which is used for caching of directory and inode objects. 
At the default value of vfs_cache_pressure=100 the kernel will attempt to reclaim dentries and inodes at a "fair" rate with respect to pagecache and swapcache reclaim. 
Decreasing vfs_cache_pressure causes the kernel to prefer to retain dentry and inode caches. 
When vfs_cache_pressure=0, the kernel will never reclaim dentries and inodes due to memory pressure and this can easily lead to out-of-memory conditions. 
Increasing vfs_cache_pressure beyond 100 causes the kernel to prefer to reclaim dentries and inodes. 
Increasing vfs_cache_pressure significantly beyond 100 may have negative performance impact. Reclaim code needs to take various locks to find freeable directory and inode objects. 
With vfs_cache_pressure=1000, it will look for 10 times more freeable objects than there are.
vm	vm.zone_reclaim_mode	default	0	prefer memory from another CPU rather than swaping
vm	vm.max_map_count	default	262144	maximum number of memory map areas a process may have. Memory map areas are used as a side-effect of calling malloc, directly by mmap and mprotect, and also when loading shared libraries.
n/a	in /etc/security/limits.conf	- nofile 1610618	fs.filemax=1610618	
max amount of files for a specific user

if value is larger than fs.filemax it will be reduce to this value

n/a	in /etc/security/limits.conf	- nproc 16384	kernel.pid_max=32768	
max amount of process for a specific user

if value is larger than kernel.pid_max it will be reduce to this value
