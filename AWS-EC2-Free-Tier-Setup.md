These are the steps I took to get PyPI Portal up and running on an Amazon Elastic Compute Cloud instance using their free tier. I didn't bother using their managed databases, the steps below include installing `redis-server` and `mariadb-server` locally on the instance.

For a production application you'll probably want to package it properly without the tests and other files, but for simplicity's sake this guide will just have you clone the repo and launch the application using systemd and Apache (using mod-wsgi). I won't bother using Python `virtualenvs` here either. This guide will assume you're running under a **RHEL7 64-bit t2.micro** EC2 instance.

## Installing Dependencies

Once you start the instance, run these commands:

```bash
sudo yum update
sudo yum install wget git httpd
wget http://dl.fedoraproject.org/pub/epel/beta/7/x86_64/python-pip-1.3.1-4.el7.noarch.rpm
wget http://dl.fedoraproject.org/pub/epel/beta/7/x86_64/redis-2.8.13-3.el7.x86_64.rpm
wget http://dl.fedoraproject.org/pub/epel/beta/7/x86_64/jemalloc-3.6.0-1.el7.x86_64.rpm
sudo yum install python-pip-1.3.1-4.el7.noarch.rpm
sudo yum install redis-2.8.13-3.el7.x86_64.rpm jemalloc-3.6.0-1.el7.x86_64.rpm
sudo systemctl enable redis
sudo systemctl start redis
sudo yum install mariadb-server MySQL-python
sudo systemctl enable mariadb-server
sudo systemctl start mariadb
mysql_secure_installation
mysql -u root -p
```

Now setup the database schema.

```mysql
CREATE USER 'pypi_service'@'localhost' IDENTIFIED BY '<insert password>';
CREATE DATABASE pypi_portal;
GRANT CREATE, INSERT, SELECT, UPDATE ON pypi_portal.* TO 'pypi_service'@'localhost';
FLUSH PRIVILEGES;
```

## Git Clone and Add User

I haven't had a chance to use Docker yet so we'll be running on the VM itself. This section will cover cloning the git repo, adding the `flask_celery` Linux user, and preparing the environment.

```bash
cd /var/www && sudo git clone https://github.com/Robpol86/Flask-Large-Application-Example.git
sudo pip install -r /var/www/Flask-Large-Application-Example/requirements.txt  # blasphemy I know.
sudo useradd -rs /sbin/nologin flask_celery
sudo mkdir -m 700 /var/log/pypi_portal /etc/pypi_portal
sudo chown flask_celery:apache /var/log/pypi_portal /etc/pypi_portal
```

We also need to overwrite some settings in the Flask config. ADMINS must remain a list, so don't omit that hyphen even if it's just one email address.

```yaml
# Save as /etc/pypi_portal/config.yml
ADMINS:
    - <your email address>
SECRET_KEY: <openssl rand -base64 64>
_SQLALCHEMY_DATABASE_PASSWORD: <insert password>
```

Lets test everything so far by creating database tables.

```bash
cd /var/www/Flask-Large-Application-Example
sudo runuser flask_celery -s /bin/bash -c "./manage.py create_all --config_prod"
```

Next we'll create three systemd .service files. One for the Flask app, another for Celery Beat, and a third for a single Celery worker.

```ini
# Save as /usr/lib/systemd/system/pypi-portal-celeryworker1.service
[Unit]
Description=PyPI Portal Celery Worker1 Daemon
After=redis.service
After=mariadb.service

[Service]
ExecStart=/var/www/Flask-Large-Application-Example/manage.py celeryworker -n1 -l /var/log/pypi_portal --config_prod
User=flask_celery
Group=flask_celery

[Install]
WantedBy=multi-user.target
```

```ini
# Save as /usr/lib/systemd/system/pypi-portal-celerybeat.service
[Unit]
Description=PyPI Portal Celery Beat Daemon
After=redis.service
After=mariadb.service

[Service]
ExecStart=/var/www/Flask-Large-Application-Example/manage.py celerybeat -l /var/log/pypi_portal --config_prod
User=flask_celery
Group=flask_celery

[Install]
WantedBy=multi-user.target
```

```ini
# Save as /usr/lib/systemd/system/pypi-portal-tornadoserver.service
[Unit]
Description=PyPI Portal Flask+Tornado Web App
After=redis.service
After=mariadb.service

[Service]
ExecStart=/var/www/Flask-Large-Application-Example/manage.py tornadoserver -p 5000 -l /var/log/pypi_portal --config_prod
User=flask_celery
Group=flask_celery

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl enable pypi-portal-celeryworker1.service
sudo systemctl enable pypi-portal-celerybeat.service
sudo systemctl enable pypi-portal-tornadoserver.service
```