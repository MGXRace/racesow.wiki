# Setting up compilation environment

> sudo apt-get -y install git

> sudo apt-get -y install gcc g++ gcc-multilib g++-multilib autoconf libtool

> sudo apt-get -y install build-essential zlib1g-dev libcurl4-openssl-dev libopenal-dev x11proto-xf86dga-dev libxxf86dga-dev libxxf86vm-dev libxinerama-dev libxcb-xinerama0-dev libxrandr-dev libjpeg-dev libpng12-dev libvorbis-dev libsdl1.2-dev libfreetype6-dev libtheora-dev

> sudo apt-get -y install ia32-libs

> mkdir -p deb/temp

> cd deb

> sudo apt-get download libx11-dev:i386 libxxf86dga-dev:i386 libxext6:i386 libxext-dev:i386 libxxf86dga1:i386 libxxf86dga-dev:i386 libxxf86vm-dev:i386 libxinerama-dev:i386 libxrender-dev:i386 libxrandr-dev:i386 libsdl1.2debian:i386 libsdl1.2-dev:i386

> for f in *.deb; do dpkg-deb -x $f temp ; done

> sudo cp --preserve=all -d -n * ./temp/usr/lib/* /usr/lib/i386-linux-gnu/

> sudo cp --preserve=all -d -n * ./temp/usr/lib/i386-linux-gnu/* /usr/lib/i386-linux-gnu/

> cd ..

> rm -rf ./deb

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

> exit

> sudo ufw insert 1 allow proto tcp to any port 8010
