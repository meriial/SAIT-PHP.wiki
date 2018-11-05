## Launch EC2

After setting up your EC2 instance, you will want to SSH into the box with

```
ssh -i /path/to/pem ec2-user@EC2_IP_ADDRESS
```

## Setup basic LAMP stack

Follow the instruction on this tutorial: 

https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/install-LAMP.html

NOTE that when you install the basic packages (at Step 3), that you should install PHP 7.2 instead of PHP 7.0, and you should additionally install the `mbstring` extension like so...

```
sudo yum install -y httpd24 php72 mysql56-server php72-mysqlnd php72-mbstring
```

If you have PHP 7.0 (or 7.1) installed already, you will want to 'upgrade' to 7.2. To do this, run...

```
sudo yum install -y php72 php72-mysqlnd php72-mbstring
sudo alternatives --set php /usr/bin/php-7.2
```

### Permissions

To have the correct permissions, you need to run the following 5 commands:

```
sudo usermod -a -G apache ec2-user
sudo chown -R ec2-user:apache /var/www
sudo chmod 2775 /var/www
find /var/www -type d -exec sudo chmod 2775 {} \;
find /var/www -type f -exec sudo chmod 0664 {} \;
```

## Install Git

```
sudo yum install -y git
```

## Setup Git-BitBucket permissions

Set up an SSH key pair

```
ssh-keygen
```

except all the defaults by pressing [ENTER]

```
cat ~/.ssh/id_rsa.pub
```

copy the public key to your _repository_ Settings -> Access Keys

## Clone Repo

```
cd /var/www
git clone your-repo-url name-of-site
```

## Setup VirtualHost

you are going to create and edit your VirtualHost config with

```
sudo nano /etc/httpd/conf.d/name-of-site-no-spaces.conf
```

and put the following in it:

```
<VirtualHost *:80>
    ServerAdmin webmaster@local.twitter
    DocumentRoot "/var/www/name-of-site/public"
    ServerName site.domain

    <Directory "/var/www/name-of-site/public">
        Require all granted
        AllowOverride All
    </Directory>
</VirtualHost>
```

Then restart Apache

```
sudo service httpd restart
```

## Install Composer

```
curl -sS https://getcomposer.org/installer | sudo php -- --install-dir=/usr/local/bin --filename=composer
```

Then in your project root (`/var/www/name-of-site`) run

```
composer install
```

A common error here is that you missed installing php72-mbstring. You can install it with

```
sudo yum install -y php72-mbstring
```

## Setup environment

Create the .env file

```
cp .env.example .env
```

Make sure to update your `.env` database keys.

## Generate Encryption Key

```
php artisan key:generate
```

## Troubleshoot with Apache logs

If you are getting 500 errors, you _might_ be able to get a clue by looking at the apache error logs.
```
cd /var/log
sudo chmod -R 777 httpd
cd httpd
tail -f error_log
```

## Create Your Database

make sure mysql is running. if not, run

```
sudo service mysqld start
```

log into your db server

```
mysql -u your-user-name -p
```

once in to mysql

```
mysql> create database your-database-name;
```