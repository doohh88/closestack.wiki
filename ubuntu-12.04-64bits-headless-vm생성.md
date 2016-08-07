sudo vmbuilder kvm ubuntu -o --suite precise --flavour virtual --arch i386 --ip 211.189.20.81 --gw 211.189.20.1 --dns 8.8.8.8 --hostname vm05 --bridge br0 --removepkg=cron --addpkg openssh-server --libvirt qemu:///system

https://www.youtube.com/watch?v=x56qS08NDGc