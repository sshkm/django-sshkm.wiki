# # Install EPEL repository
``yum install epel-release``

# # Configure SSHKM copr repository
``wget https://copr.fedorainfracloud.org/coprs/ploeffler/sshkm/repo/epel-7/ploeffler-sshkm-epel-7.repo -O /etc/yum.repos.d/ploeffler-sshkm.repo``

# # Install SSHKM
``yum install sshkm``

# # Customize SSHKM (optional)
Open the configuration file /etc/sshkm/sshkm.conf and adapt the settings to your needs.
It is recommended to use a different database than the pre-configured SQLite file.
SQLite, MySQL/MariaDB and PostgreSQL drivers are built in. For more help go to https://docs.djangoproject.com/en/1.10/ref/settings/#std:setting-DATABASES  
You can also configure LDAP fro authentication.

# # Use SSHKM
Open your browser and open the URL http://localhost/sshkm (replace localhost with your server's name)  
Login as user admin with password admin

# # Start using it
Go to settings