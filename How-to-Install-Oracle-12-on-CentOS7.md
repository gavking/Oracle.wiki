## How to Install Oracle 12C on CentOS7

# Resources:
1. https://wiki.centos.org/HowTos/Oracle12onCentos7
2. https://wiki.centos.org/HowTos/Xming
3. http://www.oracle.com/technetwork/database/enterprise-edition/downloads/database12c-linux-download-2240591.html

# Environment
  Install carried out on:  
    CentOS Linux release 7.3.1611 (Core)  
    Kernel 3.10.0-514.10.2.e17.x86_64  
  ... using:  
    Oracle Database 12c Release 1 (12.1.0.2.0) for Linux x86-64  
  ... and primarly instructions from resources 1 and 2  

# Check Environment  
  `uname -r`  
  `cat /etc/centos-release`  

# Download Oracle Install Files:
   Go to Resource 3 and grab these two exact files (you will need an Oracle Account)  
    linuxamd64_12102_database_1of2.zip  
    linuxamd64_12102_database_2of2.zip  

# [optional] Set hostname  
  `cat /etc/hostname`

# SELinux and Firewall  
   Leave the SELinux in enforcing mode as well as the firewall enabled  

# Update CentOS  
   `yum update -y`  

# Create OS users and groups for Oracle Database  
   `groupadd oinstall`  
   `groupadd dba`  
   `useradd -g oinstall -G dba oracle`  
   `passwd oracle`  

# Add the following kernel parameters to the /etc/sysctl.conf  
   fs.aio-max-nr = 1048576  
   fs.file-max = 6815744  
   kernel.shmall = 2097152  
   kernel.shmmax = 1987162112  
   kernel.shmmni = 4096  
   kernel.sem = 250 32000 100 128    
   net.ipv4.ip_local_port_range = 9000 65500   
   net.core.rmem_default = 262144   
   net.core.rmem_max = 4194304   
   net.core.wmem_default = 262144    
   net.core.wmem_max = 1048586    

# Check and apply the new values:  
   `sysctl -p`  
   `sysctl -A`  

# Specify limits for oracle user in the /etc/security/limits.conf  
   oracle soft nproc 2047  
   oracle hard nproc 16384  
   oracle soft nofile 1024  
   oracle hard nofile 65536    

# Install unzip and unzip the install files  
  `yum install -y zip unzip`  
  `unzip linuxamd64_12102_database_1of2.zip -d /stage/`  
  `unzip linuxamd64_12102_database_2of2.zip -d /stage/`  

# Modify permissions on /stage  
  `chown -R oracle:oinstall /stage/`  

# Create /u01 directory for Oracle software and /u02 for database files.  
  `mkdir /u01`    
  `mkdir /u02`   
  `chown -R oracle:oinstall /u01`   
  `chown -R oracle:oinstall /u02`   
  `chmod -R 775 /u01`   
  `chmod -R 775 /u02`   
  `chmod g+s /u01`   
  `chmod g+s /u02`   

# Install required packages  
  `yum install -y binutils.x86_64 compat-libcap1.x86_64 gcc.x86_64 gcc-c++.x86_64 glibc.i686 glibc.x86_64 \
  glibc-devel.i686 glibc-devel.x86_64 ksh compat-libstdc++-33 libaio.i686 libaio.x86_64 libaio-devel.i686 libaio- devel.x86_64 \
  libgcc.i686 libgcc.x86_64 libstdc++.i686 libstdc++.x86_64 libstdc++-devel.i686 libstdc++-devel.x86_64 libXi.i686 libXi.x86_64 \
  libXtst.i686 libXtst.x86_64 make.x86_64 sysstat.x86_64`

# Oracle needs at least 5G of swap and will check this during the install so increase the swap size by adding a swap file:  
    `dd if=/dev/zero of=/root/myswap bs=1M count=4096`  
    `chmod 600 /root/myswap`    
    `mkswap /root/myswap`    
    `swapon /root/myswap`  
    `vi /etc/fstab`
      /root/myswap  swap  swap    defaults     0 0  

Confirm swap increase with : `swapon -s` or `free -m`  

# Install the "X Window System" package group  
  `yum groupinstall -y "X Window System"`

# Oracle Installer requires a GUI which can be achieved by two methods (I used
method 2):  
  1) Login from a Linux machine with a GUI:  
      `ssh -X oracle@centos7.example.com`  
  2) Use a Microsoft Windows desktop with an SSH Client (PuTTY) and an X-Windows terminal emulator (Xming).Follow the instructions at Resource 2 to install Xming on Windows. Be sure to "Enable X11 forwarding" for the PuTTY session.  

# Starting the installation  
  Login in to machine as "oracle" user using PuTTY with X11 forwarding enabled and run:
  `/stage/database/runInstaller`

  If X-Windows is setup correctly it should open a GUI for the install

  Options chosen during Oracle Installation Configuration:  
  Desktop Class  
  Oracle base: /u01/app/oracle  
  Software location: /u01/app/oracle/product/12.1.0/dbhome_1  
  Database file location: /u02/app/oracle/oradata  
  Database edition: Enterprise Edition  
  Character set: Unicode(AL32UTF8)  
  OSDBA group: dba  
  Global database name: orcl.example.com  
  Admin Password: sys  
  Confirm password: sys  
  Deselect "Create as Container database"  
  Inventory Directory: /u01/app/oraInventory  

  A window will pop up asking for two scripts to be run as Root. Open another PuTTY session as Root and run these two scripts:  
  `/u01/app/oraInventory/orainstRoot.sh`  
  `/u01/app/oracle/product/12.1.0/dbhome_1/root.sh`  

  After a few minutes the installation should complete.  

# Configure the Firewall  
  Login as Root and check the active zones  
    `firewall-cmd --get-active-zones`  
  Open Ports on the public zone   
    `firewall-cmd --zone=public --add-port=1521/tcp --add-port=5500/tcp --add-port=5520/tcp --add-port=3938/tcp --permanent`  
  Restart firewall  
      `firewall-cmd --reload`  
  Confirm ports  
      `firewall-cmd --list-ports` 

# Set up the Shell Environment variables
Login as oracle user and run:
 `export ORACLE_BASE=/u01/app/oracle`          
 `export ORACLE_HOME=/u01/app/oracle/product/12.1.0/db_home1`          
 `export ORACLE_OWNR=oracle`          
 `export PATH=$PATH:$ORACLE_HOME/bin`  

# Loggin in to SQLPlus on the system:  
  SSH into VM and run:  
    `sqlplus sys@orcl as sysdba/sys`

# Manage database with Oracle Enterprise Manager:  
    https://10.0.0.8:5500/em  
  ... change IP as appropriate
# Enable the Scott/tiger database   
  Login as sys  
  alter user scott account unlock;  
  conn scott/tiger  

# Connect from SQLDeveloper  
  Username: sys as sysdba  
  Password: sys  
  Hostname: 10.0.0.8 ( or whatever the machine IP is)  
  Port: 1521  
  SID: orcl  

# Starting the Database and Listener after System Restart
//start the database
Login as 'oracle' user and run:
 `sqlplus / as sydba`
 `startup`
Start the listener to allow external connections
 `lsnrctl start`  
Check listener is ok
 `lsnrctl status`    

# Stopping Oracle  
`lsnrctl stop`  
`dbshut`  
If above failed login as sysdba user:  
`sqlplus / as sysdba`  
At SQL> type shutdown command:  
SQL> shutdown  