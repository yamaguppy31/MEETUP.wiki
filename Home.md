[VMをつなげるためのセットアップ]
vim /etc/sysconfig/network-scripts/ifcfg-eth0
ONBOOT=yes
BOOTPROTO=dhcp
/etc/rc.d/init.d/network restart

[]
#phpupdate
yum remove php-*

sudo yum install epel-release
sudo rpm -Uvh http://rpms.famillecollet.com/enterprise/remi-release-6.rpm

yum update

yum install --enablerepo=remi,remi-php70 php php-devel php-mbstring php-pdo php-gd php-xml php-mcrypt php-pecl-zip postgresql postgresql-server php-pgsql
yum install httpd

chkconfig postgresql on
chkconfig httpd on

service httpd start
service postgresql initdb
service postgresql start

echo '<?php phpinfo(); ?>' > /var/www/html/info.php


vim /etc/sysconfig/iptables
-A INPUT -m state --state NEW -m tcp -p tcp --dport 80 -j ACCEPT

service iptables restart

curl -sS https://getcomposer.org/installer | php

mv ~/composer.phar /usr/local/bin/composer


yum install gcc curl-devel expat-devel gettext-devel openssl-devel zlib-devel perl-ExtUtils-MakeMaker
wget https://www.kernel.org/pub/software/scm/git/git-2.2.0.tar.gz
tar -zxf git-2.2.0.tar.gz
cd git-2.2.0
make prefix=/usr/local all
make prefix=/usr/local install
git --version

git clone https://github.com/yamaguppy31/MEETUP.git
cp .env.sample .env
composer update
php artisan key:generate

chmod 777 storage/*
chmod 777 storage/framework/*
chmod 777 ./bootstrap/cache/


vim /etc/httpd/conf/httpd.conf
DocumentRoot "/var/www/MEETUP/public"

