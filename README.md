This activity has been created as part of the 42 curriculum by hhammi.



Born2beRoot



Description



Born2beRoot is a system administration project introducing virtualization, Linux server configuration, system security and resource monitoring.



The objective is to configure a secure Linux virtual machine without a graphical interface while implementing strict security policies and automated monitoring.



Project description



Operating system



I chose Debian 13 (Trixie) because of its stability, extensive documentation, lightweight installation and accessibility for beginners in system administration.



Debian vs Rocky Linux



Debian



Rocky Linux



Uses APT and DEB packages



Uses DNF and RPM packages



Large community and software repositories



Designed for enterprise environments



Uses AppArmor in this project



Uses SELinux in this project



Accessible for beginners



More complex initial configuration



Debian is suitable for lightweight servers and learning Linux administration. Rocky Linux is particularly suitable for enterprise environments but can require more advanced configuration.



AppArmor vs SELinux



Both are Mandatory Access Control security systems.



AppArmor restricts application access using profiles, primarily based on file paths.



SELinux uses security labels and policies to control interactions between processes and system resources.



AppArmor was selected because of its integration with Debian and its relatively straightforward configuration.



UFW vs firewalld



UFW provides a simple interface for managing firewall rules.



firewalld provides dynamic firewall management using zones and services.



UFW was selected to restrict incoming connections to port 4242.



VirtualBox vs UTM



VirtualBox is a virtualization platform available on Windows, Linux and macOS.



UTM is a virtualization and emulation application primarily designed for Apple devices, based on QEMU and Apple virtualization technologies.



VirtualBox was selected because the host computer runs Windows.



System configuration



Operating system: Debian 13.



Hypervisor: VirtualBox.



Hostname: hhammi42.



User: hhammi.



User groups: sudo and user42.



Virtual disk: approximately 8 GB.



Partition management: LVM.



Disk encryption: LUKS2.



Logical volumes: root, home and swap.



Security module: AppArmor.



Firewall: UFW.



Remote access: OpenSSH on port 4242.



Root SSH login: disabled.



Task scheduler: Cron.



No graphical desktop environment.



Security policies



The configured password policy includes:



Password expiration after 30 days.



Minimum of 2 days between password changes.



Warning 7 days before expiration.



Minimum password length of 10 characters.



At least one uppercase letter, one lowercase letter and one digit.



No more than three consecutive identical characters.



Username restrictions.



Password similarity restrictions for non-root users.



The sudo configuration includes three authentication attempts, a custom error message, mandatory TTY usage, restricted command paths and input/output logging under /var/log/sudo/.



Monitoring



The Bash script /usr/local/bin/monitoring.sh displays:



System architecture and kernel version.



Physical and virtual CPU counts.



RAM utilization.



Disk utilization.



CPU utilization.



Last system boot.



LVM status.



Active TCP connections.



Logged-in users.



IPv4 and MAC addresses.



Number of sudo commands.



Cron is configured to execute the script at startup and every ten minutes.



Instructions



Starting the virtual machine



Open VirtualBox.



Select the Born2BeRoot virtual machine.



Start the machine.



Unlock the encrypted disk.



Log in using the configured user account.



SSH connection



With the VirtualBox NAT port forwarding rule configured:



ssh -p 4242 hhammi@127.0.0.1



Running the monitoring script manually



sudo /usr/local/bin/monitoring.sh



Managing scheduled monitoring



sudo crontab -l

sudo crontab -e



The scheduled tasks can be commented out to interrupt automatic monitoring without modifying the script.



Checking the configuration



lsblk

sudo ufw status

sudo aa-status

sudo visudo -c

systemctl status ssh

systemctl status cron



No compilation is required.



Resources



Debian documentation: https://www.debian.org/doc/



Debian Wiki: https://wiki.debian.org/



VirtualBox documentation: https://www.virtualbox.org/manual/



Rocky Linux documentation: https://docs.rockylinux.org/



AppArmor documentation: https://apparmor.net/



Linux manual pages: https://man7.org/linux/man-pages/



OpenSSH documentation: https://www.openssh.com/manual.html



AI usage



ChatGPT was used to assist with configuration auditing, understanding Linux administration commands, troubleshooting SSH and drafting this README.



The commands were executed and their results inspected on the virtual machine during the configuration and testing process.

