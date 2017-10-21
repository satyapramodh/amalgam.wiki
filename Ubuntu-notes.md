# Merge list
## remove the corrupt list and update again
sudo rm /var/lib/apt/lists/* -vf

Windows and Ubuntu dual boot `time` issue

    http://ubuntuhandbook.org/index.php/2016/05/time-differences-ubuntu-1604-windows-10/



# Shorten terminal path

To change it "permanently" <br>
In your ~/.bashrc, find the following section: 

    if [ "$color_prompt" = yes ]; then
        PS1='${debian_chroot:+($debian_chroot)}\[\033[01;32m\]\u@\h\[\033[00m\]:\[\033[01;34m\]\w\[\033[00m\]\$ '
    else
        PS1='${debian_chroot:+($debian_chroot)}\u@\h:\w\$ '
    fi
  

Remove the @\h, and replace the \w with an uppercase \W, so that it becomes: 


    if [ "$color_prompt" = yes ]; then
        PS1='${debian_chroot:+($debian_chroot)}\[\033[01;32m\]\u\[\033[00m\]:\[\033[01;34m\]\W\[\033[00m\]\$ '
    else
        PS1='${debian_chroot:+($debian_chroot)}\u:\W\$ '
    fi


Save, exit, close terminal and start another to see the result. <br>