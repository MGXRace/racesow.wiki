# Setting up compilation environment

> sudo apt-get -y install git

> sudo apt-get -y install gcc

> sudo apt-get -y install g++

> sudo apt-get -y install gcc-multilib

> sudo apt-get -y install g++-multilib

> sudo apt-get -y install autoconf

> sudo apt-get -y install libtool

> sudo apt-get -y install build-essential zlib1g-dev libcurl4-openssl-dev libopenal-dev x11proto-xf86dga-dev libxxf86dga-dev libxxf86vm-dev libxinerama-dev libxcb-xinerama0-dev libxrandr-dev libjpeg-dev libpng12-dev libvorbis-dev libsdl1.2-dev libfreetype6-dev libtheora-dev

> sudo apt-get -y install libopenal-dev:i386 libxxf86dga-dev:i386 libxinerama-dev:i386 libxcb-xinerama0-dev:i386 libxxf86vm-dev:i386

> sudo apt-get download libxrandr2:i386 libxrandr-dev:i386 libxrender1:i386 libxrender-dev:i386 libsdl1.2-dev

> sudo dpkg --force-all -i libxrandr2_1.4.0-1ubuntu2_i386.deb && rm libxrandr2_1.4.0-1ubuntu2_i386.deb

> sudo dpkg --force-all -i libxrandr-dev_1.4.0-1ubuntu2_i386.deb && rm libxrandr-dev_1.4.0-1ubuntu2_i386.deb

> sudo dpkg --force-all -i libxrender1_0.9.8-1_i386.deb && rm libxrender1_0.9.8-1_i386.deb

> sudo dpkg --force-all -i libxrender-dev_0.9.8-1_i386.deb && rm libxrender-dev_0.9.8-1_i386.deb

> sudo dpkg --force-all -i libsdl1.2-dev_1.2.15-5ubuntu1_i386.deb && rm libsdl1.2-dev_1.2.15-5ubuntu1_i386.deb

# Setting up the buildbot

> sudo apt-get install buildbot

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
