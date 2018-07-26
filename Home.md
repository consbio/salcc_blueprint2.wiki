## Server setup ##

* Install caddy according to: https://www.digitalocean.com/community/tutorials/how-to-host-a-website-with-caddy-on-ubuntu-16-04
* more notes here: https://github.com/mholt/caddy/tree/master/dist/init/linux-systemd   (this gets it setup with systemd; config copied below)
* install node (via PPA route) & npm: https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-ubuntu-16-04
* install yarn: https://yarnpkg.com/lang/en/docs/install/#linux-tab
* install node-gyp globally (otherwise it doesn't build properly): `sudo npm install -g node-gyp` (there may be other issues w/ missing deps that need to be built)
* `sudo apt-get install -y make automake gcc build-essential g++ cpp libc6-dev libstdc++6 man-db autoconf pkg-config zlib1g-dev libcairo2-dev libgles2-mesa-dev libgbm-dev libllvm3.9 libprotobuf-dev libxxf86vm-dev xvfb mesa-common-dev libgl1-mesa-dev`  (required for mapbox gl)


### Setup framebuffer (required for mapbox gl)
Add Xvfb as a system service:
* `sudo vim /etc/systemd/system/xvfb.service` with the following contents:
```
[Unit]
Description=X Virtual Frame Buffer Service
After=network.target

[Service]
ExecStart=/usr/bin/Xvfb :99 -screen 0 1024x768x24

[Install]
WantedBy=multi-user.target
```
make sure it runs properly:
* `sudo service xvfb start`
* `sudo service xvfb status`

Note that the environment variable `DISPLAY=:99` needs to be set before starting up the `mbgl-server`.

Create user for the application `sudo adduser app --disabled-password`
* `sudo usermod -a -G www-data app`
* `sudo usermod -a -G www-data ubuntu`

* `sudo mkdir /var/www`
* `sudo chown -R www-data:www-data /var/www`
* `sudo chmod -R g+rwX /var/www`
* `sudo mkdir /salcc`
* `sudo mkdir /salcc/tilesets`
* `sudo chown -R app:www-data /salcc`
* `sudo chown -R app:www-data /tilesets`   (TODO: there needs to be a better way!)

### Configuration
* `sudo su app`
* `cd ~/salcc_blueprint2`
* `cp .env.example .env.production` and fill out variables.  Add `DISPLAY=:99`

### Install Flask and Gunicorn
* `sudo su root`
* `sudo apt-get install -y python3 python3-pip`
* As `app` user
* `cd ~/salcc_blueprint2`
* `pipenv --three`
* `pipenv install`
* `pipenv shell`
* verify that the application runs: `export FLASK_APP=api` and `flask run`.  Then from a new shell, `curl localhost:5000/report/I1`.  If this is unsuccessful, it will print an error message here and in the first shell.  If successful, Ctrl-C to kill it.
* verify that gunicorn loads it properly: `gunicorn api:app -b 0.0.0.0:8001 --env DATA_DIR=/var/www/data`.  Test it on this new port.
* as ubuntu user, `sudo vim /etc/systemd/system/flask.service` with the following contents:
```
;NoNewPrivileges=true

[Unit]
Description=Flask SALCC Report server
Documentation=https://github.com/consbio/salcc_blueprint2
After=network-online.target
Wants=network-online.target systemd-networkd-wait-online.service

[Service]
Restart=on-failure
RestartSec=60

; User and group the process will run as.
User=app
Group=www-data

WorkingDirectory=/home/app/salcc_blueprint2
EnvironmentFile=/home/app/salcc_blueprint2/.env.production
ExecStart=/usr/local/bin/pipenv run gunicorn api:app -b 0.0.0.0:8001
ExecReload=/bin/kill -USR1 $MAINPID

[Install]
WantedBy=multi-user.target
```
then make sure it works: 
* `sudo service flask start`
* `sudo service flask status`

Note: this doesn't restart properly on server restart, so you have to `sudo service flask restart` it.



### Install mapbox GL renderer
* install ruby: `sudo apt install ruby`
* install cmake: `sudo apt install cmake`
* `sudo gem install xcpretty`
* as `app` in `~`, `git clone git@github.com:consbio/mapbox-gl-static-render.git`
* `cd mapbox-gl-static-render`
* `npm install @mapbox/mapbox-gl-native`
* `yarn install`

Verify that mapbox gl renderer got installed correctly:
`./node_modules/.bin/mbgl-server -t tiles -p 8002`

And hit it from a different ssh session:
`curl http://localhost:8002/render`  (will return errors about missing fields)

If you get this error:
`Error: /lib/x86_64-linux-gnu/libz.so.1: version `ZLIB_1.2.9' not found`, see: https://github.com/lovell/sharp/issues/860

Possible solution (from [here](https://github.com/lovell/sharp/issues/892#issuecomment-357486662)):
```
wget https://zlib.net/fossils/zlib-1.2.9.tar.gz
tar -zxvf zlib-1.2.9.tar.gz
cd zlib-1.2.9.tar.gz
./configure --prefix=/usr/local/zlib
make
sudo make install
```

This seems to be mostly obviated by order in which `sharp` is imported in `mbgl-renderer` and is fixed in later versions.

* as ubuntu user, `sudo vim /etc/systemd/system/mbgl-server.service` with the following contents:
```
;NoNewPrivileges=true

[Unit]
Description=Mapbox GL server
Documentation=https://github.com/consbio/mbgl-renderer
After=network-online.target
Wants=network-online.target systemd-networkd-wait-online.service

[Service]
Restart=on-failure
RestartSec=60

; User and group the process will run as.
User=app
Group=www-data

WorkingDirectory=/home/app/salcc_blueprint2
EnvironmentFile=/home/app/salcc_blueprint2/.env.production
ExecStart=/home/app/salcc_blueprint2/node_modules/.bin/mbgl-server -t /salcc/tilesets -p 8002
ExecReload=/bin/kill -USR1 $MAINPID

[Install]
WantedBy=multi-user.target
```
then make sure it works: 
* `sudo service mbgl-server start`
* `sudo service mbgl-server status`


## Uploading data
Copy up tiles from local machine:
* `scp salcc_id.mbtiles salcc:/tmp`
* `scp blueprint_2_1.mbtiles salcc:/tmp`

Copy up feature data from local machine:
* `scp data.zip salcc:/tmp`


then on remote machine:
* delete old data if needed: `rm -rf /var/www/data/*`
* `sudo mv /tmp/data.zip /var/www`
* `cd /var/www`
* `sudo chown app:www-data data.zip`
* `sudo su app`
* `unzip data.zip`
* `rm data.zip`
* `mv /tmp/*.mbtiles /salcc/tilesets`




Put this in /etc/caddy/Caddyfile:

```
m.blueprint.salcc.databasin.org {
    root /var/www
    gzip
    tls bcward@consbio.org

    proxy /services localhost:8000 {
        transparent
    }

    proxy /report localhost:8001 {
        transparent
    }
}
```


* Install go 1.8 according to the installation instructions on the Golang site.
* as ubuntu user: `cd /opt` 
* `sudo mkdir go`
* `sudo chown -R app:www-data go`
* `sudo su app`
* make directories: go/src, go/pkg, go/bin
* make directory go/src/github.com/consbio and cd to that dir
* `git clone https://github.com/consbio/mbtileserver`
* cd into that repo, and `go build .`

* as ubuntu user, create systemd config file: `/etc/systemd/system/mbtilserver.service:

```
[Unit]
Description=MBTileserver
Documentation=https://github.com/consbio/mbtileserver
After=network-online.target
Wants=network-online.target systemd-networkd-wait-online.service

[Service]
Restart=on-abnormal

; User and group the process will run as.
User=www-data
Group=www-data

WorkingDirectory=/opt/go/src/github.com/consbio/mbtileserver
ExecStart=/opt/go/src/github.com/consbio/mbtileserver/mbtileserver -p 8000 -d /salcc/tilesets
ExecReload=/bin/kill -USR1 $MAINPID

[Install]
WantedBy=multi-user.target
```

then make sure it works: 
* `sudo service mbtileserver start`
* `sudo service mbtileserver status`


### Caddy Systemd config - in case you need it (setup per the instructions at the top)
```
[Unit]
Description=Caddy HTTP/2 web server
Documentation=https://caddyserver.com/docs
After=network-online.target
Wants=network-online.target systemd-networkd-wait-online.service

[Service]
Restart=on-failure
StartLimitInterval=86400
StartLimitBurst=5

; User and group the process will run as.
User=www-data
Group=www-data

; Letsencrypt-issued certificates will be written to this directory.
Environment=CADDYPATH=/etc/ssl/caddy

; Always set "-root" to something safe in case it gets forgotten in the Caddyfile.
ExecStart=/usr/local/bin/caddy -log stdout -agree=true -conf=/etc/caddy/Caddyfile -root=/var/tmp
ExecReload=/bin/kill -USR1 $MAINPID

; Use graceful shutdown with a reasonable timeout
KillMode=mixed
KillSignal=SIGQUIT
TimeoutStopSec=5s

; Limit the number of file descriptors; see `man systemd.exec` for more limit settings.
LimitNOFILE=1048576
; Unmodified caddy is not expected to use more than that.
LimitNPROC=64

; Use private /tmp and /var/tmp, which are discarded after caddy stops.
PrivateTmp=true
; Use a minimal /dev
PrivateDevices=true
; Hide /home, /root, and /run/user. Nobody will steal your SSH-keys.
ProtectHome=true
; Make /usr, /boot, /etc and possibly some more folders read-only.
ProtectSystem=full
; … except /etc/ssl/caddy, because we want Letsencrypt-certificates there.
;   This merely retains r/w access rights, it does not add any new. Must still be writable on the host!
ReadWriteDirectories=/etc/ssl/caddy

; The following additional security directives only work with systemd v229 or later.
; They further retrict privileges that can be gained by caddy. Uncomment if you like.
; Note that you may have to add capabilities required by any plugins in use.
;CapabilityBoundingSet=CAP_NET_BIND_SERVICE
;AmbientCapabilities=CAP_NET_BIND_SERVICE
;NoNewPrivileges=true

[Install]
WantedBy=multi-user.target
```


### Get repository setup
* add an SSH key to github to allow us to access repository, per instructions here: https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/#generating-a-new-ssh-key
* copy the key to github: https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/
* Note: `pbcopy` is not available, so use `cat .ssh/id_rsa.pub` and copy the contents to the key field in github
* `git clone git@github.com:consbio/salcc_blueprint2.git` and `cd salcc_blueprint2`
* `yarn install`  (note: this now installs mapbox gl and compiles from source, so it will take a LONG time)


### To Build and deploy ###
* `sudo su app`
* `cd ~/salcc_blueprint2`
* `yarn deploy`


### To restart caddy ###
* `sudo service caddy restart`
* then `sudo service caddy status` to make sure it came up correctly
