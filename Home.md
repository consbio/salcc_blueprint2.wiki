# Server setup #

### Install dependencies

* Install caddy according to: https://www.digitalocean.com/community/tutorials/how-to-host-a-website-with-caddy-on-ubuntu-16-04
* Make sure that `/etc/ssl/caddy` is readable by group (AFTER creating group below): `sudo chmod -R g+rwx /etc/ssl/caddy`
* more notes here: https://github.com/mholt/caddy/tree/master/dist/init/linux-systemd   (this gets it setup with systemd; config copied below)
* install node (via PPA route) & npm: https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-ubuntu-16-04
* install yarn: https://yarnpkg.com/lang/en/docs/install/#linux-tab
* install node-gyp globally (otherwise it doesn't build properly): `sudo npm install -g node-gyp` (there may be other issues w/ missing deps that need to be built)
* `sudo apt-get install -y make automake gcc build-essential g++ cpp libc6-dev libstdc++6 man-db autoconf pkg-config zlib1g-dev libcairo2-dev libgles2-mesa-dev libgbm-dev libllvm3.9 libprotobuf-dev libxxf86vm-dev xvfb mesa-common-dev libgl1-mesa-dev`  (required for mapbox gl)
* install cmake: `sudo apt install cmake` (required to build `mbgl-renderer`)
* install ruby: `sudo apt install ruby`  (possibly not required?)
* `sudo gem install xcpretty` (possibly not required)

### Setup accounts and directories

Create user for the application `sudo adduser app --disabled-password`
* `sudo usermod -a -G www-data app`
* `sudo usermod -a -G www-data ubuntu`

* `sudo mkdir /var/www`
* `sudo chown -R www-data:www-data /var/www`
* `sudo chmod -R g+rwX /var/www`
* `sudo mkdir /salcc`
* `sudo mkdir /salcc/tilesets`
* `sudo chown -R app:www-data /salcc`


### Project Repository and Configuration

* `sudo su app`
* add an SSH key to github to allow us to access repository, per instructions here: https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/#generating-a-new-ssh-key
* copy the key to github: https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/
* Note: `pbcopy` is not available, so use `cat .ssh/id_rsa.pub` and copy the contents to the key field in github
* `git clone git@github.com:consbio/salcc_blueprint2.git` and `cd salcc_blueprint2`
* `cp .env.example .env.production` and fill out variables.  Add `DISPLAY=:99`


### Install and build mbtileserver

* Install go 1.8 according to the installation instructions on the Golang site.
* as ubuntu user: `cd /opt` 
* `sudo mkdir go`
* `sudo chown -R app:www-data go`
* `sudo su app`
* make directories: go/src, go/pkg, go/bin
* make directory go/src/github.com/consbio and cd to that dir
* `git clone https://github.com/consbio/mbtileserver`
* cd into that repo, and `go build .`

### Install Flask and Gunicorn
* `sudo su root`
* `sudo apt-get install -y python3 python3-pip`

As `app` user
* `cd ~/salcc_blueprint2`
* `pipenv --three`
* `pipenv install`
* `pipenv shell`
* verify that the application runs: `export FLASK_APP=api` and `flask run`.  Then from a new shell, `curl localhost:5000/report/I1`.  If this is unsuccessful, it will print an error message here and in the first shell.  If successful, Ctrl-C to kill it.
* verify that gunicorn loads it properly: `gunicorn api:app -b 0.0.0.0:8001 --env DATA_DIR=/var/www/data`.  Test it on this new port.

### Install JS dependencies including Mapbox-GL
As `app` user
* `yarn install`  (installs mapbox gl and compiles from source, so it will take a LONG time)

Verify that mapbox gl renderer got installed correctly:
`./node_modules/.bin/mbgl-server -t /tiles -p 8002`

And hit it from a different ssh session:
`curl http://localhost:8002/render`  (will return errors about missing fields)

Then `CTRL-C` in the first shell to shutdown `mbgl-server`.

Note that the environment variable `DISPLAY=:99` needs to be set before starting up the `mbgl-server`.  This is handled in the `.env` setup.

## Deploy JS / frontend
As `app` user:
* `cd ~/salcc_blueprint2`
* `yarn deploy` (builds and copies to static directory hosted by caddy)


### Setup services ###

As `ubuntu` user from within repository root (TODO: need repo in different dir than app user home):
* `sudo cp deploy/Caddyfile /etc/caddy/`
* `sudo cp deploy/service/* /etc/systemd/system/`

Verify that each service runs properly.  For each service name in `deploy/service/<service_name>.service`
* `sudo service <service_name> start`
* `sudo service <service_name> status` (look for errors or success)
* `sudo service <service_name> stop`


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

## Code update checklist

When the repo is updated, you most likely need to:

As `app` user:
* `pipenv install`
* `yarn install`
* `yarn deploy`

As `ubuntu` user:
Restart all services.  Make sure to inspect their status to determine that they restarted correctly.


## Troubleshooting

### Common error cases:
if `xvfb` service is not running, `mbgl-server` will crash when it is requested to render an image.  If it crashes, the `flask` service will generate a server error condition and complain about response being disconnnected: `'Remote end closed connection without response'`

*To fix*: start `xvfb` and restart `mbgl-server`

### After reboot or start / stop of instance (as `ubuntu` user):
* `sudo service mbtileserver restart`
* `sudo service flask restart`
* `sudo service xvfb restart`
* `sudo service mbgl-server restart`
