## Server setup ##

* Install caddy according to: https://www.digitalocean.com/community/tutorials/how-to-host-a-website-with-caddy-on-ubuntu-16-04
* more notes here: https://github.com/mholt/caddy/tree/master/dist/init/linux-systemd
* install node (via PPA route) & npm: https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-ubuntu-16-04
* install yarn: https://yarnpkg.com/lang/en/docs/install/#linux-tab
* install node-gyp globally (otherwise it doesn't build properly): `sudo npm install -g node-gyp` (there may be other issues w/ missing deps that need to be built)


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
* `mv production.env .env`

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
TODO: hook this up to supervisor / systemctl


### Install mapbox GL renderer
Install a bunch of dependencies:
* `sudo apt-get install -y make automake gcc build-essential g++ cpp libc6-dev libstdc++6 man-db autoconf pkg-config zlib1g-dev libcairo2-dev libgles2-mesa-dev libgbm-dev libllvm3.9 libprotobuf-dev libxxf86vm-dev xvfb`
* `sudo apt install mesa-common-dev libgl1-mesa-dev`

* install ruby: `sudo apt install ruby`
* install cmake: `sudo apt install cmake`
* `sudo gem install xcpretty`
* as `app` in `~`, `git clone git@github.com:consbio/mapbox-gl-static-render.git`
* `cd mapbox-gl-static-render`
* `npm install @mapbox/mapbox-gl-native`
* `yarn install`



## Uploading data

On the remote machine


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

### Get repository setup
* add an SSH key to github to allow us to access repository, per instructions here: https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/#generating-a-new-ssh-key
* copy the key to github: https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/
* Note: `pbcopy` is not available, so use `cat .ssh/id_rsa.pub` and copy the contents to the key field in github
* `git clone git@github.com:consbio/salcc_blueprint2.git` and `cd salcc_blueprint2`
* `yarn install`


### To Build and deploy ###
* `sudo su app`
* `yarn deploy`



### TODO: cleanup and integrate above ###
Mount the second disk per instructions here:
https://scottlinux.com/2017/04/28/how-to-add-a-second-disk-to-an-ec2-instance-in-aws/

