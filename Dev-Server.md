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
