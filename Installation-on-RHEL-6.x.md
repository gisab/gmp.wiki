# Installation procedure for RHEL 6.x and CENTOS 6.x

### Pre-requirements

This guide assume you already have a MySQL or MariaDB DB running somewhere that may host the GMP DB.

### Add GMP RPM Repository

Open a shell and as root user run this command:
```
wget -O /etc/yum.repos.d/gmp.repo https://raw.githubusercontent.com/gisab/gmp/master/packages/gmp-repository.repo --no-check-certificate
```

After this command is executed, check that file `/etc/yum.repos.d/gmp.repo` exists.

### Install the GMP with all the pre-required packages

On the same shell run this command:
```
yum install copernicus-gmp-rhel6
```
and follow the installation

### Configure GMP

You need GMP to point to a DB; to set the connection properties, run the command ```gmp-configure```.
You can re-run this command as needed. The user configured connection properties are cached in the file ```/usr/local/gmp/lib/configure.res```. If you want to reconfigure GMP run the command:
```
gmp-configure -- reconfigure
```

### Set username and password for data download

The credential for the download are stored in the ```target``` table. Update username and password fields as needed. As example consider this SQL statement:
```
update target set username='myusername', password='mypassword' where type='oda';
```

### Check the local repository path

GMP will start to download products creating a local repository. The location is specified in the ```target``` table; `$PRJ` is replaced with the installation folder, i.e. `/usr/local/gmp/`.
For example, if you want to create the repository in `/data` folder, consider this SQL statement:
```
update target set rep='/data' where type='oda';
```

### Start and Stop the service

GMP is conceived to be run from system crond. The configuration file is stored in `/etc/cron.d/gmp-crond`.
To **start** the service run the command:
```
gmp-service start
```
This command will make the folder executed by crond `/usr/local/gmp/os-configuration/cron.5min` a symbolik link to the folder `/usr/local/gmp/os-configuration/cron.5min.offline` which permanently contains the link to the GMP executable.

To **stop** the service run the command:
```
gmp-service stop
```
which will unlink the crond folder.

To **check** the service status:
```
gmp-service status
```

### Open the GMP Interface

GMP interface is accessible with any browser as it is based on PHP and Javascript pages rendered via apache.
To see the interface, ensure apache is running with the commands:
```
service httpd status
service httpd start
```
and point the browser to [[http://localhost/gmp]].

### Monitor the execution

All GMP executables stores the log in the folder `/usr/local/gmp/log/`. In case the partition is not sized for this, you can replace the physical folder with a symbolic link to another partition.
