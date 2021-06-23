
# 1. Overview  
Red Hat Virtualization Manager(RHVM) is one of the core components of Red Hat Virtualization environment. The rhvm provides centralized management for a virtualized environment. A number of different interfaces can be used to access the rhvm. Each interface facilitates access to the virtualized environment in a different manner.  
The RHVM provides graphical interfaces and an Application Programming Interface(API), each interface connects to the Manager, an application delivered by an embedded instance of the Red Hat JBoss Enterprise Application Platform. There are a number of other components which support the RHVM in addition to Red Hat JBoss Enterprise Application Platform.
# 2. Confiugre Host
Firstly we need to install a Red Hat Enterprise Linux base operating system (RHEL-7.8) and configure it as rhevm requirements.  
Set up a new virtual machine(RHEL7.8) by KVM with the following values:
* memory:4096
* cpu:2
* disk:50G  

(1). Configure Hostname  
Firstly, we check the default hostname by command `#hostname`, then add it to `/etc/hostname`.  
Note: no need to rename the hostname, otherwise will make error when setup rhevm below, because the DNS server can't analysis the renamed hostname.  
```
# hostname
bootp-73-5-244.rhts.eng.pek2.redhat.com
# cat /etc/hostname 
localhost.localdomain
bootp-73-5-244.rhts.eng.pek2.redhat.com
```    
(2). Configure `/etc/hosts`  
Then we configure the /etc/hosts file with hostname, which is a mapping of hosts to IP address, then we can connect or ping the system by IP or hostname.  
```
#vi /etc/hosts
110.73.5.244 bootp-73-5-244.rhts.eng.pek2.redhat.com
```  
(3). Disable Firewall  
And we need to stop/disable the firewall service.  
`#systemctl disable firewalld         #permanent#`  
  or  
```
#systemctl stop firewalld            #temporary#
#iptables -F                         #temporary#
```
# 3. Install RHVM Packages
Then we can start to install the rhevm packaged by yum option, it will install all dependent packages by auto from above repos.
```
# subscription-manager repos --disable='*' --enable=rhel-7-server-rpms --enable=rhel-7-server-supplementary-rpms --enable=rhel-7-server-rhv-4.3-manager-rpms --enable=rhel-7-server-rhv-4-manager-tools-rpms --enable=rhel-7-server-ansible-2.9-rpms --enable=jb-eap-7.2-for-rhel-7-server-rpms
# yum update
# yum install rhevm ovirt-engine-cli
```
# 4. Configure RHVM
After we have installed the rhevm package and dependencies, we must configure the rhvm using the engine-setup command. This command will ask us a series of questions and after we provide the required values for all questions, applies that configuration and then we can start the ovirt-engine service.  
After start engine-setup, it will guide us through several distinct configuration stages, each comprising several steps that require us input, but the suggested configuration defaults are provided in square brackets, if the suggested value is acceptable for a given step, we can just press **Enter** to accept it.    
**Note**: Most of the values we can press Enter to accept the suggested options, besides below 3 points:  
* For FQDN, must check if it matches the default hostname, if yes, press Enter.    
But if we have renamed the hostname or other connection issue, will result in below fail info:    
```
[WARNING] Failed to resolve dhcp-128-73.nay.redhat.com using DNS, it can be resolved only locally.
```
* For firewall, we select "No" to setup.  
* Set the admin password by manual.  

# 5.Setup the RHEVM host
 
