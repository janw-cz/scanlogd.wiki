I have fixed the scanlogd libpcap support for capturing on all interfaces of the linux machine. I have also modified the default libpcap setting to capturing on all interfaces.

## Why?
* When capturing on all interfaces, you can detect portscans on a Linux router for a whole network behind the router.
* You can also detect portscans originating from your network.

## Why libpcap?
* With Linux RAW sockets the Linux firewall (iptables/nftables) drops packets before passing them to scanlogd. This makes scanlogd very limited with restrictive firewall settings.
* libnids is not maintained for 7 years

## Why scanlogd?
* scanlogd can detect SYN scan (nmap -sS)
* performance of scanlogd (in means of CPU usage) is excellent
