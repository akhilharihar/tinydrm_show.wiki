To show terminal on display for current login session:

```shell
pi@raspberrypi:~ $ con2fbmap 1 1
```

To permanently show terminal on display, add `fbcon=map:1` at the end of line in `/boot/cmdline.txt` file.

```shell
pi@raspberrypi:~ $ echo $(cat /boot/cmdline.txt) "fbcon=map:1" | sudo tee /boot/cmdline.txt 
```