# Setting up the buildbot

> sudo apt-get install buildbot

> sudo apt-get install git

> sudo adduser buildbot

> sudo echo "DenyUsers buildbot" >> /etc/ssh/sshd_config

> sudo service ssh restart

> sudo -s -H -u buildbot

> cd

> mkdir -p www/bin

> buildbot create-master qfusion-master

> mv qfusion-master/master.cfg.sample qfusion-master/master.cfg

> buildslave create-slave qfusion-slave localhost:9989 buildbot buildbot

> echo "Victor Luchits <vic@picmip.org>" >qfusion-slave/info/admin

> echo `hostname` >qfusion-slave/info/host

> buildslave start qfusion-slave

> sudo ufw insert 1 allow proto tcp to any port 8010

# Setting up compilation environment

> sudo apt-get install gcc

> sudo apt-get install build-essential zlib1g-dev libcurl4-openssl-dev libopenal-dev x11proto-xf86dga-dev libxxf86dga-dev libxxf86vm-dev libxinerama-dev libxcb-xinerama0-dev libxrandr-dev libjpeg-dev libpng12-dev libvorbis-dev libsdl1.2-dev libfreetype6-dev libtheora-dev

> sudo apt-get install build-essential zlib1g-dev libcurl4-openssl-dev libopenal-dev x11proto-xf86dga-dev libxxf86dga-dev libxxf86vm-dev libxinerama-dev libxcb-xinerama0-dev libxrandr-dev libjpeg-dev libpng12-dev libvorbis-dev libsdl1.2-dev libfreetype6-dev libtheora-dev package-name:i386