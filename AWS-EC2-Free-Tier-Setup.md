These are the steps I took to get PyPI Portal up and running on an Amazon Elastic Compute Cloud instance using their free tier. I didn't bother using their managed databases, the steps below include installing redis-server and mariadb-server locally on the instance.

This guide will assume you're running under a **RHEL7 64-bit t2.micro** instance.

## Installing Dependencies

Once you start the instance, run these commands:

```bash
sudo yum update
sudo yum install wget git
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