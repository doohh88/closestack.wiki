vmbuilder kvm ubuntu -o --suite precise --flavour virtual --arch i386 --ip 211.189.20.171 --gw 211.189.20.1 --dns 8.8.8.8 --hostname myvm02 --bridge br0 --pass 12345 --mem 2048 --cpus 2 --rootsize 10240 --removepkg=cron --addpkg openssh-server --libvirt qemu:///system

***

* vm spec

**[disk]**

ubuntu@myvm02:~$ df -h

Filesystem      Size  Used Avail Use% Mounted on

/dev/sda1       9.4G  561M  8.4G   7% /

udev           1005M  4.0K 1005M   1% /dev

tmpfs           202M  192K  202M   1% /run

none            5.0M     0  5.0M   0% /run/lock

none           1007M     0 1007M   0% /run/shm

**[cpu]**

ubuntu@myvm02:~$ grep -c processor /proc/cpuinfo

2

**[ram]**

ubuntu@myvm02:~$ cat /proc/meminfo | grep MemTotal

MemTotal:        2061456 kB



***


*설치과정
https://www.youtube.com/watch?v=x56qS08NDGc

*vmbuilder options docs
http://manpages.ubuntu.com/manpages/wily/man1/vmbuilder.1.html


----virt-install 사용 (console로 install 진행)


 sudo virt-install --virt-type=kvm --name vm02 --ram 1024 --vcpus=1 --os-variant=rhel5 --hvm --graphics none --extra-args "console=ttyS0" --location /home/suyeon/iso/CentOS-7-x86_64-Minimal-1511.iso  --network bridge=virbr0 --disk path=/home/suyeon/images/vm02.img,size=20



sudo virt-install --name newVM02 --vcpus 1 --ram=512 --hvm --graphics none --location /home/suyeon/iso/CentOS-6.8-x86_64-minimal.iso --os-variant=virtio26 --disk=/home/suyeon/images/newVM02.img,size=20 --network bridge=br0 --extra-args “ks=/home/suyeon/centos6.ks,console=ttyS0” 


https://linux.die.net/man/1/virt-install