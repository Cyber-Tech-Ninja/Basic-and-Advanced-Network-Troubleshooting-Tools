# Basic-and-Advanced-Network-Troubleshooting-Tools

ip addr show
ip addr del <ipaddres/subnetmask> dev eth0
ip addr add <ipaddr/24> brd(brodcast) + dev eth0
route -n ----> to display default gateway
ip route list/ip route show ---> to display the routing table
route add default gw <ip address> eth0 ---> to configure default gway
cat /etc/resolv.conf ----> show the DNS servers being used to resolve domain names 
traceroute

******WINDOWS TROUBLESHOOTING OMMANDS *******
ipconfig /all
ipconfig /? | more
ipconfig/dispalydns | more
ipconfig /flushdns empty the dns cache
ipconfig /displaydns | findstr amazon --> to dispaly a particaular dns name
tracert 
netstat -b ---> 
arp -a
getmac
netsh interface ipv4 set address name="Ethernet 2" addr=192.168.100.104 or mask=255.0.0.0.




