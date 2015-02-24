# Connecting and Common Tasks

The dev server currently lives at https://chronicle.dev.mozaws.net and is manually updated with new code periodically. It'll probably get replaced with an ops-built stack at some point.

## Common Tasks

### Chronicle stuff

Code location: `/home/ec2-user/chronicle`

Config location: `/home/ec2-user/chronicle/config/local.json`

Log location: `/var/log/messages`

Bounce the server: `sudo service chronicle-www restart`

Pull updates to the server and restart: `git pull && npm install && grunt build:production && sudo service chronicle-www restart`

Note, if grunt complains, you can try `grunt build:production --force` to get around it.

### nginx stuff

Config location: `/etc/nginx/conf.d/chronicle.conf` and `/etc/nginx/nginx.conf`.

Log location: `/var/log/nginx/error.log` and `/var/log/nginx/access.log`

Bounce nginx: `sudo service nginx restart`

### systemd stuff

Config location: `/etc/systemd/system/chronicle-www.service`


## Getting Started

1. Add this stanza to your `$HOME/.ssh/config` file (create that file if it doesn't already exist):

```bash
Host chronicle-web
  HostName 54.149.16.47
  User ec2-user
  PreferredAuthentications publickey
  IdentityFile ~/.ssh/chronicle.pem
```

2. Get the `chronicle.pem` file from someone on the team. Currently Jared and Nick have copies.

3. You might need to log out to pick up the ssh config changes, I'm not sure (sorry)

4. Connect to the server like this: `ssh chronicle-web`.


# AWS Architecture for ops

![chronicle overview diagram](http://cl.ly/image/2X460W0R0g2T/download/Image%202015-02-09%20at%2011.50.53%20AM.png)

## chronicle-elb

### Instances

![chronicle-elb instances](http://cl.ly/image/2C0945373n2X/download/Image%202015-02-09%20at%209.29.01%20AM.png)


### Health Check

![chronicle-elb health check](http://cl.ly/image/2N2y3M1M0J3S/download/Image%202015-02-09%20at%209.29.54%20AM.png)


### Security Group

![chronicle-elb security group](http://cl.ly/image/012s442L351c/download/Image%202015-02-09%20at%209.30.58%20AM.png)

## chronicle-web

### Description

![chronicle-web description](http://cl.ly/image/22473V3R3B1K/download/Image%202015-02-09%20at%209.50.41%20AM.png)

### Security Group

![chronicle-web security group](http://cl.ly/image/1o3N0l1x3v3K/download/Image%202015-02-09%20at%209.41.10%20AM.png)

### Install

```
sudo yum install nodejs
sudo yum install npm
sudo yum install nginx
sudo service nginx start
sudo yum install redis
sudo service redis start
sudo yum install postgresql

sudo npm install -g bower grunt-cli

git clone https://github.com/mozilla/chronicle.git
cd chronicle
# copy and edit config (details out of band)
cp config/local.json.example config/local.json


npm install
./bin/migrate.js
grunt build:production
# after creating/enabling chronicle-www service (below)
sudo service chronicle-www restart
```

#### chronicle-www service

##### /etc/systemd/system/chronicle-www.service

```
[Service]
WorkingDirectory=/home/ec2-user/chronicle
ExecStart=/usr/bin/node bin/www
Restart=always
StandardOutput=syslog
StandardError=syslog
SyslogIdentifier=chronicle-www
User=ec2-user
Group=ec2-user
```

#### nginx

##### /etc/nginx/conf.d/chronicle.conf

```
server {
  listen 80;
  server_name chronicle.dev.mozaws.net;
  return 301 https://$server_name$request_uri;
}

server {
  listen 81;
  server_name chronicle.dev.mozaws.net;
  root /home/ec2-user/chronicle/public;

  location ~ ^/(scripts)|(styles)|(images)/ {
    expires max;
  }

  location / {
    proxy_pass http://localhost:8080;
  }

  add_header "X-UA-Compatible" "IE=Edge,chrome=1";
}
```

## chronicle-elasticsearch

### Description

![chronicle-elasticsearch description](http://cl.ly/image/0h0i2F343s3i/download/Image%202015-02-09%20at%209.50.08%20AM.png)

### Security Group

![chronicle-elasticsearch security group](http://cl.ly/image/3q252W2B2N3A/download/Image%202015-02-09%20at%209.48.49%20AM.png)

### Install

```
sudo yum install java-1.7.0-openjdk
sudo yum install elasticsearch
```

## chronicle-postgresql


### Description

![chronicle-postgresql description](http://cl.ly/image/3F3N2b1h0W14/download/Image%202015-02-09%20at%209.53.38%20AM.png)


### Security Group

![chronicle-postgresql security group](http://cl.ly/image/321j1w0a201y/download/Image%202015-02-09%20at%209.54.21%20AM.png)