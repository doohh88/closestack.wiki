sudo virt-install --virt-type=kvm \

--name VM_NAME \

--ram 1024 --vcpus=1 --os-variant=rhel5 --hvm --graphics none  --location /home/suyeon/iso/CentOS-7-x86_64-Minimal-1511.iso --network bridge=virbr0 --disk path=/home/suyeon/images/160930ver02.img,size=20 --autostart --extra-args='ks=http://211.189.20.11:8080/files/centos7ver2.ks console=tty0 console=ttyS0,115200n8 ip=211.189.20.172 netmask=255.255.255.0 gateway=211.188.20.1 dns=8.8.8.8'




[복사용]
sudo virt-install --virt-type=kvm --name VM_NAME --ram 1024 --vcpus=1 --os-variant=rhel5 --hvm --graphics none  --location /home/suyeon/iso/CentOS-7-x86_64-Minimal-1511.iso --network bridge=virbr0 --disk path=/home/suyeon/images/160930ver02.img,size=20 --autostart --extra-args='ks=http://211.189.20.11:8080/files/centos7ver2.ks console=tty0 console=ttyS0,115200n8 ip=211.189.20.172 netmask=255.255.255.0 gateway=211.188.20.1 dns=8.8.8.8'