## Install components and requirements
`yum install -y epel-release`  
`yum install -y mariadb-server rabbitmq-server httpd`  
`yum install -y gcc python34 python34-devel python34-pip mariadb-devel postgresql-devel openldap-devel httpd-devel`

## Create user, group, directories, ... for Celery
```bash
groupadd celery
useradd -g celery -M -s /sbin/nologin celery
mkdir /var/run/celery
mkdir /var/log/celery
chown celery.celery /var/log/celery /var/run/celery
```

## Install python packages and wsgi
```bash
pip3.4 install https://github.com/sshkm/django-menu/archive/master.zip
pip3.4 install https://github.com/sshkm/django-sshkm/archive/master.zip
pip3.4 install mod_wsgi
mod_wsgi-express install-module
```

## Configure httpd
Add the following lines to the end of /etc/httpd/conf/httpd.conf:  
```
LoadModule wsgi_module /usr/lib64/httpd/modules/mod_wsgi-py34.cpython-34m.so

Alias /static/ /usr/lib/python3.4/site-packages/sshkm/static/

<Directory /usr/lib/python3.4/site-packages/sshkm/static/>
  Require all granted
</Directory>

WSGIScriptAlias / /usr/lib/python3.4/site-packages/sshkm/wsgi.py
WSGIDaemonProcess sshkm user=apache group=apache
WSGIProcessGroup sshkm

<Directory /usr/lib/python3.4/site-packages>
  <Files wsgi.py>
    Require all granted
  </Files>
</Directory>
```

## Configure SSHKM
/etc/sshkm/sshkm.conf
```
ALLOWED_HOSTS = ['*']

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': 'sshkm',
        'USER': 'sshkm',
        'PASSWORD': 'sshkm',
    }
}
```

## Configure Celery systemd-unit
```bash
cat >/etc/systemd/system/celery.service << EOL
[Unit]
Description=Celery Service
After=network.target

[Service]
Type=forking
User=celery
Group=celery
EnvironmentFile=-/etc/sysconfig/celery
WorkingDirectory=/usr/lib/python3.4/site-packages
ExecStart=/bin/sh -c '\${CELERY_BIN} multi start \${CELERYD_NODES} \\
  -A \${CELERY_APP} --pidfile=\${CELERYD_PID_FILE} \\
  --logfile=\${CELERYD_LOG_FILE} --loglevel=\${CELERYD_LOG_LEVEL} \${CELERYD_OPTS}'
ExecStop=/bin/sh -c '\${CELERY_BIN} multi stopwait \${CELERYD_NODES} \\
  --pidfile=\${CELERYD_PID_FILE}'
ExecReload=/bin/sh -c '\${CELERY_BIN} multi restart \${CELERYD_NODES} \\
  -A \${CELERY_APP} --pidfile=\${CELERYD_PID_FILE} \\
  --logfile=\${CELERYD_LOG_FILE} --loglevel=\${CELERYD_LOG_LEVEL} \${CELERYD_OPTS}'

[Install]
WantedBy=multi-user.target
EOL
```

```bash
cat >/etc/sysconfig/celery << EOL
# Name of nodes to start
# here we have a single node
CELERYD_NODES="w1"
# or we could have three nodes:
#CELERYD_NODES="w1 w2 w3"

# Absolute or relative path to the 'celery' command:
CELERY_BIN="/usr/bin/celery"
#CELERY_BIN="/virtualenvs/def/bin/celery"

# App instance to use
# comment out this line if you don't use an app
CELERY_APP="sshkm"
# or fully qualified:
#CELERY_APP="proj.tasks:app"

# How to call manage.py
CELERYD_MULTI="multi"

# Extra command-line arguments to the worker
CELERYD_OPTS="--time-limit=300 --concurrency=8"

# - %n will be replaced with the first part of the nodename.
# - %I will be replaced with the current child process index
#   and is important when using the prefork pool to avoid race conditions.
CELERYD_PID_FILE="/var/run/celery/%n.pid"
CELERYD_LOG_FILE="/var/log/celery/%n%I.log"
CELERYD_LOG_LEVEL="INFO"
EOL
```

`systemctl daemon-reload`

## Enable and start services
```bash
systemctl enable rabbitmq-server.service
systemctl start rabbitmq-server.service

systemctl enable celery.service
systemctl start celery.service

systemctl enable mariadb.service
systemctl start mariadb.service

systemctl enable httpd.service
systemctl start httpd.service
```

## Create Database
```bash
mysql
create database sshkm;
create user 'sshkm'@'localhost' identified by 'sshkm';
grant all on sshkm.* to 'sshkm'@'localhost';
exit
```

## Start working
Connect to http://youhost and login as user admin (default password: admin).  
In the settings menu you can change the password and upload the master private and public key which is used later to connect to your servers to deploy all other public keys.  
Now you can define hosts, groups, keys, os-users and the permissions which are combining everything.  
In the hosts-menu you can deploy your configurations to the host/s.