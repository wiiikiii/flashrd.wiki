Welcome to the flashrd wiki!

### Topics
[customized chroot builds](https://github.com/yellowman/flashrd/wiki/customized-chroot-builds)

### Change speed on serial connection

On the device:

    rw  # open filesystem for changes
    vi /etc/boot.conf # edit boot params
    # stty com0 9600|19200|38400|56800|115200
    # set tty com0

    vi /etc/ttys
    # find line with tty00 and change speed from booting as well
    
### Installing ports
### Change some files inside the prepared image and store them
