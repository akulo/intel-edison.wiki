Unfortunately you cant install mongodb on edison using opkg.
Here are simple steps to to install it from tar ball.


Download latest 32 bit Linux distribution of mongodb from <https://www.mongodb.org/downloads>. You can do it by following command:
> cd ~

> wget https://fastdl.mongodb.org/linux/mongodb-linux-i686-3.0.6.tgz


Extract the files from the downloaded archive
> tar -zxvf mongodb-linux-i686-3.0.6.tgz
 
cd into new directory
> cd mongodb-linux-i686-3.0.6

Create directories for data and logs
> mkdir data

> mkdir logs

Run mongodb
> /home/root/mongodb-linux-i686-3.0.6/bin/mongod --dbpath /home/root/mongodb-linux-i686-3.0.6/data --fork --logpath /home/root/mongodb-linux-i686-3.0.6/logs/mongodb.log