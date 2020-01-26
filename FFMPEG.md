`sudo apt-get install pkg-config autoconf automake libtool`
`git clone https://github.com/mstorsjo/fdk-aac.git`
`cd fdk-aac`
`./autogen.sh`
`./configure --enable-shared --enable-static`
`make`
`sudo make install`
`sudo ldconfig`
`sudo apt-get install libomxil-bellagio-dev -y`
`git clone https://github.com/FFmpeg/FFmpeg.git`
`cd FFmpeg`
`sudo ./configure --arch=armel --target-os=linux --enable-gpl --enable-omx --enable-omx-rpi --enable-nonfree --enable-libfdk-aac `
`sudo make -j4`
`sudo make install`