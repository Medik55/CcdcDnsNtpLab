# What is DNS
- Domain Name System
- translates easy to remember names into ip addresses
	- via resolving, forward and reverse
- dns is the phonebook
- dns can also be about privacy
	- keeping dns queries local prevents sending data to higher providers
## Bind files
- `name.conf.local` - where you define custom zones for forward and reverse lookups
- `.db` - holds actual zone data, A records, PTR records
- `db.root` - stores root servers, have to create this one
## Forward Zone
- maps names to IP addresses
- A records - links hostnames to IP addresses
	- Others include CName (aliases), MX (mail server records), TXT (for text based data)
- Internal vs Public DNS
	- Internal - handles names and zones inside network
	- Public - handles names on the internet, outside your network
## Set up reverse lookup zone
- opposite of a forward zone
- maps an IP address to a hostname
	- instead of asking what is the ip address of `domain`, you're asking what domain owns `ip address`
		- important for logging, email servers, traffic recognition
- reverse zones use special records
	- most common is PTR record - ip to name
## Dynamic DNS
- allows clients update own dns clients locally
- tied to DHCP server
	- when hands out IP address, update DNS records
- DNS server can act as a forwarder
	- passes requests to another DNS server
- DNS can act as a recursive resolver
	- starts from scratch and figures out answer itself
	- 13 main root servers, highest authority for dns servers
	- root servers stored in special `db.root` file in Bind9
- DNS server (in demo) set up in recursive only mode
	- solves everything on its own

## Talk about subnets
- large networks split into smaller sub-nets
- ensure efficient use of IP addresses
- improves security by isolating different parts of a network
- allows better control of different areas of a network
	- show graph of reserved ip address ranges
- each ip subnet works independently, but attaches to the larger part
- IP addresses
	- digital address for the internet
	- IPv4 - 4 bytes - 255.255.255.255 - 0.0.0.0
	- IPv6 - 16 bytes - FFFF:FFFF:FFFF:FFFF:FFFF:FFFF:FFFF:FFFF - 0:::::::0
- Subnet Masks
	- determine how IP address is split between subnet portion and host portion
		- how much of the ip address is reserved for the network, and how much is usable by the individual device
- IP address classes
	- Class A - large networks, 16M hosts, ISPs
	- Class B - medium networks, 65K hosts, universities and large businesses
	- Class C - small networks, 254 hosts, small offices and home networks
	- Class D - multicast groups, sending info to many IP addresses at once, streaming
	- Class E - experimental and research, advanced networking protocols
- Subnetting calculations
	- IP address - 192.168.1.0
	- Subnet Mask - 255.255.255.0
		- convert to binary
		- FF.FF.FF.00 = /8
		- 
	- number of zeros in subnet mask determines number of possible sub addresses
	- 8 zeros - 2^8 = 256 possible addresses: 2 reserved, 254 usable
	- Example
		- IP address 10.0.0.0/24
		- 32 - 24 = 8 free zeros -> 256 possible addresses
		- reserve 3 zeros for subnets = 2^3 = 8 possible subnets
		- each subnet has 2^5 - 2 possible addresses = 32 possible: 30 usable

# Steps for LAB
1) On the `Server` VM
2) Switch into root user (you'll need it a lot)
	1) `> sudo su -`
### 3) Add Buster Backports to apt sources
	1) `sudo nano /etc/apt/sources.list`
	2)  replace sources.list with archived sources and add buster backports
	3) reference `/home/vagrant/dnsScripts` to find the replacement file
``` /etc/apt/sources.list
deb http://archive.debian.org/debian/ buster main contrib non-free
deb-src http://archive.debian.org/debian/ buster main contrib non-free

deb http://archive.debian.org/debian-security buster/updates main contrib non-free
deb-src http://archive.debian.org/debian-security buster/updates main contrib non-free

deb http://archive.debian.org/debian/ buster-backports main
deb-src http://archive.debian.org/debian buster-backports main
```
	3) Ctrl+O (Save), Ctrl+X (Exit)
	4) `sudo apt update; sudo apt upgrade -y`
		1) select `no configuration` to the mail server popup

### 4) Install Bind9, utils, docs, and dnsutils
	1) `sudo apt install bind9 bind9utils bind9-doc dnsutils -y`


### 4.5) Testing Bind9
	1) `sudo systemctl start bind9`
	2) `sudo systemctl status bind9`
	3) `sudo systemctl restart bind9` - and then status again
	4) Send a query - `dig @localhost ccdc.lab`
		1) should return the A list for the query, domain is working if so
		2) DNS is usually done by whatever pushes down, such as DHCP
			1) either force DHCP to push IP address of DNS server or change on each individual machine
	5) find your linux machine's current DNS server - `cat /etc/resolv.conf`
		1) this will be the same location between all distros
		2) distros only change packages, not major file configurations
	6) `ping dnstest.lab.local` - test if dns works
	7) Testing will be done after making the forward, reverse, and recursive modifications to bind9
### 5) Forward DNS
- Define Custom Zone
	- `cd /etc/bind; ls;`
	- `nano named.conf.local`
	- reference `/home/vagrant/dnsScripts` to find the replacement file
``` named-conf-local
zone "ccdc.lab" { # the name is whatever you pick
	type master; # primary record for the zone
	file "/etc/bind/db.ccdc.lab"; # file path to zone records
	allow-update { none; }; # no dynamic updates allowed
};
```
- Define Custom Zone cont'd
	- `cp db.local db.ccdc.lab - copies template to make new file
	- `nano db.ccdc.lab
	- reference `/home/vagrant/dnsScripts` to find the replacement file
``` db-ccdc-lab
$TTL 604800
@ IN SOA dnsServer.ccdc.lab. admin.ccdc.lab. (
1; Serial
604800; Refresh
86400; Retry
2419200; Expire
604800 ) ; Negative Cache TTL
);

; Name Servers
@ IN NS dnsServer.ccdc.lab.

; A Records
#dnstest IN A IP.OF.THE.MACHINE
dnsServer IN A 192.168.56.1
dnsClient IN A 192.168.56.2
```
- Define Custom Zone cont'd
	- TTL - Time to Leave - 
	- SOA - `dnsServer.ccdc.lab` - who is the authority of the zone
	- `admin.lab.local` - email for administrator for zone
	- Serial - increment every time zone gets updated, record keeping
	- Refresh, Retry, Expire - timings for dns record lifespan and request rates
	- Negative Cache TTL - lifespan of a failed lookup
	- Name Servers and A records
		- `Name Server` - shows the authoritative nameserver
		- `A Records` - relates name of dns record and IP address
- `sudo systemctl restart bind9`
- `sudo systemctl status bind9`
- test forward lookup
	- `dig @192.168.56.1 ccdc.lab`

### 6) Reverse DNS
- Define Custom reverse Zone
	- `cd /etc/bind; ls;`
	- `nano named.conf.local
	- reference `/home/vagrant/dnsScripts` to find the *second*  replacement file`
``` named-conf-local
## add below to named.conf.local
zone "56.168.192.in-addr.arpa" { # the name is the IP address, backwards
	type master; # primary record for the zone
	file "/etc/bind/db.192.168.56"; # file path to zone records
	allow-update { none; }; # no dynamic updates allowed
};
```
- Define Custom Zone cont'd
	- `cp db.127 db.192.168.56 - copies template to make new file
	- `nano db.192.168.56
	- reference `/home/vagrant/dnsScripts` to find the replacement file
``` db-192-168-56
$TTL 604800
@ IN SOA dnsServer.ccdc.lab. admin.ccdc.lab. (
1; Serial
604800; Refresh
86400; Retry
2419200; Expire
604800 ) ; Negative Cache TTL
);

; Name Servers
@ IN NS dnsServer.ccdc.lab.

; PTR Records
#LastOctal IN PTR dnstest.lab.local.
1 IN PTR dnsServer.ccdc.lab.
2 IN PTR dnsClient.ccdc.lab.
```
- Define Custom Zone cont'd
	- `PTR Records` - relates name of dns record and IP address
- `sudo systemctl restart bind9`
- `sudo systemctl status bind9`
- test reverse lookup
	- `dig -x 192.168.56.1 @192.168.56.1`

### 7) Recursive DNS
- create db.root file in /etc/bind
	- `sudo wget -O /etc/bind/db.root https://www.internic.net/domain/named.root`
	- Capital O ^^
- view root servers - `cat db.root`
- configure `named.conf.options`
	- `nano named.conf.options`
	- reference `/home/vagrant/dnsScripts` to find the replacement file
``` named-conf-options
options {
	directory "/var/cache/bind";
	
	#// no forwarders - this server will perform full recursion
	#// forwarders { };
	
	#// allow queries only from your subnet
	allow-query {
		192.168.1.0/24;
	};
	
	#// allow recursive queries only from your subnet
	allow-recursion {
		192.168.1.0/24;
	};
	
	recursion yes;
	
	#// enables auto validation of received dns info
	dnssec-validation auto;
	
	#// listen only on this servers ip
	listen-on {
		192.168.1.55;
	};
	
	#// disable IPv6 completely
	#// listen-on-v6 { none; };
};
```
- save and restart/status bind9 service

### 8) Setting permissions, ownership, and logging
	1) Give `bind` user and group the correct permissions
		1) change folder user and group to `bind`
		2) `sudo chown -R bind:bind /etc/bind`
		3) `sudo chown -R bind:bind /var/cache/bind`
	2) For logging
		1) `sudo mkdir -p /var/log/bind`
		2) `sudo chown -R bind:bind /var/log/bind`
	3) after adding new files, update permissions and ownership for those files
		1) permissions should be 644 for everything except rndc.key
		2) rndc.key should be 640
	4) Set DNS server on both machines `echo "nameserver 192.168.56.1" >> /etc/resolv.conf`

### 9) On Client Machine
	1) Set DNS server on both machines `echo "nameserver 192.168.56.1" >> /etc/resolv.conf`
	2) `dig @192.168.56.1 ccdc.lab` - confirm forward lookups working
	3) `dig -x 192.168.56.2 @192.168.56.1` - confirm reverse lookups working
	4) `ping dnsServer.ccdc.lab`
	5) `ping dnsClient.ccdc.lab`

### 10) Tools
	1) dig
	2) nslookup
	3) host
	4) ping

### 11) Logging locations for dns and netowrking
	1) /var/log/syslog
	2) /var/log/messages
	3) /var/log/bind
	4) usually error messages will tell you where to look for more info