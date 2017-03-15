This also works with CentOS, Oracle Linux, Scientific Linux, ...
# Install EPEL repository
``yum install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm``

# Configure SSHKM copr repository
```
yum install wget
wget https://copr.fedorainfracloud.org/coprs/ploeffler/sshkm/repo/epel-7/ploeffler-sshkm-epel-7.repo -O /etc/yum.repos.d/sshkm.repo
```

# Install SSHKM
``yum install sshkm``

# Customize SSHKM (optional)
Open the configuration file /etc/sshkm/sshkm.conf and adapt the settings to your needs.  
It is recommended to use a different database than the pre-configured SQLite file.  
SQLite, MySQL/MariaDB and PostgreSQL drivers are built in. For more help go to https://docs.djangoproject.com/en/1.10/ref/settings/#std:setting-DATABASES  
You can also configure LDAP for authentication.

# Firewall and SELinux
Firewall and SELinux settings are currently work in progress.  
You have two options:  
## Disable
```
systemctl disable firewalld.service
sed 's/^SELINUX=.*/SELINUX=disabled/g' /etc/selinux/config
shutdown -r now
```
## Configure
```
# allow to connect to HTTP
firewall-cmd --zone=public --add-service=http
firewall-cmd --permanent --zone=public --add-service=http

# install SELinux utils
yum install policycoreutils-python

# allow httpd to write to SQLite DB
semanage fcontext -a -t httpd_sys_rw_content_t '/usr/lib/sshkm/lib/python2.7/site-packages/sshkm/db.sqlite3'
restorecon -v '/usr/lib/sshkm/lib/python2.7/site-packages/sshkm/db.sqlite3'

# allow httpd to write to project directory
semanage fcontext -a -t httpd_sys_rw_content_t '/usr/lib/sshkm/lib/python2.7/site-packages/sshkm'
restorecon -v '/usr/lib/sshkm/lib/python2.7/site-packages/sshkm'

# allow http to connect to ssh
setsebool -P httpd_can_network_connect 1
```

# Login to SSHKM
Open your browser and open the URL http://localhost/sshkm (replace localhost with your server's name)  
Login as user admin with password admin

# Start using it
Go to settings to change your password and upload the public/private key to use to deploy your future configurations.  
Read further documentation, start using SSHKM and deploy your SSH keys.