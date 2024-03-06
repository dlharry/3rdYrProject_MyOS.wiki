there is a service running on my POP OS Linux system that is used for blind people. It is called brltty. (Not exactly sure what is does) It seems that the suggested way to eliminate this problem is to disable the service as below. (It worked for me)

`sudo systemctl stop brltty-udev.service`

`sudo systemctl mask brltty-udev.service`