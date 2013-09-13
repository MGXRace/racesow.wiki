# Setting up compilation environment

> sudo apt-get -y install git

> sudo apt-get -y install gcc g++ gcc-multilib g++-multilib autoconf libtool

> sudo apt-get -y install build-essential zlib1g-dev libcurl4-openssl-dev libopenal-dev x11proto-xf86dga-dev libxxf86dga-dev libxxf86vm-dev libxinerama-dev libxcb-xinerama0-dev libxrandr-dev libjpeg-dev libpng12-dev libvorbis-dev libsdl1.2-dev libfreetype6-dev libtheora-dev

> sudo apt-get -y install ia32-libs

> mkdir temp

> sudo apt-get download libx11-dev:i386

> sudo dpkg --force-all -i libx11-dev_1.4.99.1-0ubuntu2.1_i386.deb

> sudo apt-get download libxxf86dga-dev:i386

> dpkg-deb -x libxxf86dga-dev_1.1.2-1ubuntu0.1_i386.deb data.tar.gz temp

> sudo cp ./temp/usr/lib/libXxf86dga.a /usr/lib/i386-linux-gnu/

> sudo apt-get download libxext-dev:i386

> dpkg-deb -x libxext-dev_1.3.0-3ubuntu0.1_i386.deb data.tar.gz temp

> sudo cp ./temp/usr/lib/i386-linux-gnu/libXext.a /usr/lib/i386-linux-gnu/

> sudo apt-get download libxxf86dga-dev:i386

> dpkg-deb -x  libxxf86dga-dev_1.1.2-1ubuntu0.1_i386.deb data.tar.gz temp

> sudo cp ./temp/usr/lib/libXxf86dga.a /usr/lib/i386-linux-gnu/

> sudo apt-get download libxxf86vm-dev:i386

> dpkg-deb -x libxxf86vm-dev_1.1.1-2ubuntu0.1_i386.deb temp

> sudo cp ./temp/usr/lib/i386-linux-gnu/libXxf86vm.a /usr/lib/i386-linux-gnu/

> sudo apt-get download libxinerama-dev:i386

> dpkg-deb -x libxinerama-dev_1.1.1-3ubuntu0.1_i386.deb temp

> sudo cp ./temp/usr/lib/i386-linux-gnu/libXinerama.a /usr/lib/i386-linux-gnu/

> sudo apt-get download libxrender-dev:i386

> dpkg-deb -x libxrender-dev_0.9.6-2ubuntu0.1_i386.deb temp

> sudo cp ./temp/usr/lib/i386-linux-gnu/libXrender.a /usr/lib/i386-linux-gnu/

> sudo apt-get download libxrandr-dev:i386

> dpkg-deb -x libxrandr-dev_1.3.2-2ubuntu0.2_i386.deb temp

> sudo cp ./temp/usr/lib/i386-linux-gnu/libXrandr.a /usr/lib/i386-linux-gnu/

> rm -rf ./temp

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
