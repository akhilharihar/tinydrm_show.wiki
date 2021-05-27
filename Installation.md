Download or clone this repo and run configure script. cd to the generated build folder and run make.

```shell
pi@raspberrypi:~ $ git clone https://github.com/akhilharihar/tinydrm_show.git
pi@raspberrypi:~ $ cd tinydrm_show
```
Run `./configure -h` to get a list of available drivers

```shell
pi@raspberrypi:~ $ ./configure driver_name
pi@raspberrypi:~ $ cd build
pi@raspberrypi:~ $ make
pi@raspberrypi:~ $ sudo make install
```

To enable display, add `dtoverlay=driver_name` at the end of `/boot/config.txt`

Reboot your system for the changes to take effect.