# Real machine or virtual?
Okerr is rather big and complex project: web application (apache/uwsgi), database, mailserver, message broker, few okerr systemd daemons. If you run any other software on server, you will need to be accurate to integrate it. So, we **strongly recommend** to use dedicated (real or virtual) server for okerr. At least when trying to use it for first time.

`okerr-install.py` is recommended way to install and it will be described here. There is checklist for [manual install](Manual install) but it's not recommended unless you're very familiar with okerr.

# Step 1 Prepare LXC container
~~~
# host
lxc-create -n okerr -t download -- --dist=debian --release=buster --arch=amd64
~~~

# Step 2a (recommended)
~~~
# host: start and attach
lxc-start -n okerr
lxc-attach -n okerr

# VM
apt install git python3
git clone https://gitlab.com/yaroslaff/okerr-dev.git /opt/okerr
~~~

## Step 2b (alternative: okerr sources are on host machine)
~~~
# host machine
mkdir /var/lib/lxc/okerr/rootfs/opt/okerr
~~~

Edit `/var/lib/lxc/okerr/config`, add mount option to config (replace path to okerr-dev repo): 
~~~
lxc.mount.entry = /home/USERNAME/repo/okerr-dev /var/lib/lxc/okerr/rootfs/opt/okerr none bind 0 0
~~~

Continue preparation:
~~~
# start and attach
lxc-start -n okerr
lxc-attach -n okerr

# VM
mkdir /opt/okerr
apt install git python3

~~~

# Step 3: Install
Replace email in command and run:
~~~
# inside VM
cd /opt/okerr

# All default values. user: okerr@example.com password: okerr_default_password
./okerr-install.py --local --email USER@EMAIL.COM

# Or explicitly
./okerr-install.py --fix --apache --rmq --email USER@EMAIL.COM --pass MyPass
~~~
Now, wait a little, it will install lot of debian packages, python modules, configures everything, on my notebook this takes 11 minutes.

# Step 4: Post-install configuration
By default, okerr configured to use host dev.okerr.com, you can set it in /etc/hosts (pointing to IP address of VM) e.g.:
~~~
192.168.122.219 dev.okerr.com
~~~
or set/add other hostname in `/etc/okerr/local.d/local.conf` and `/etc/apache2/sites-available/okerr.conf` .

Make sure you can send mail from this host. If needed - reconfigure postfix for this (by default it uses hostname 'okerr'). 

~~~conf
myhostname = okerr  #replace to your valid hostname

# inet_protocols = all
inet_protocols = ipv4
~~~

Also, you may want to set settings FROM and SERVER_EMAIL in local config (`/etc/okerr/okerr.conf`). Defaults:
~~~
SERVER_EMAIL = 'noreply@okerr.com'
FROM = '"okerr robot" <noreply@okerr.com>'
~~~


# Use
Log in to http://dev.okerr.com/ it's fully working.