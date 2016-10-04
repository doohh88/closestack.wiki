sudo virt-install \

--virt-type=kvm \       hypervisort는 kvm이용

--name VM_NAME \        VM NAME

--ram 1024 \            RAM 크기

--vcpus=1 \             Virtual CPU 갯수(1,2,4)

--os-variant=rhel5 \    OS계열(redhat계열)

--hvm \                 전가상화

--graphics none \       그래픽X

--location /home/suyeon/iso/CentOS-7-x86_64-Minimal-1511.iso \       OS의 .iso파일위치

--disk path=/home/suyeon/images/completeVM03.img,size=20 \           생성될 VM 이미지 저장경로,size(GB)

--autostart \           컴퓨터 실행시 자동시작

--extra-args='ks=http://211.189.20.11:8080/files/centos7ver3.ks ip=211.189.20.172 netmask=255.255.255.0 gateway=211.189.20.1 dns=8.8.8.8 console=tty0 console=ttyS0,115200n8'

자동설치를 위한 옵션
1) kickstart configuration파일 위치, 2)vm의 ip주소/netmask/gateway/dns, 3)host컴퓨터에서 console로 접속하기위한 option



[복사용]
sudo virt-install --virt-type=kvm --name completeVM03 --ram 1024 --vcpus=1 --os-variant=rhel5 --hvm --graphics none --location /home/suyeon/iso/CentOS-7-x86_64-Minimal-1511.iso --disk path=/home/suyeon/images/completeVM03.img,size=20 --autostart --extra-args='ks=http://211.189.20.11:8080/files/centos7ver3.ks ip=211.189.20.172 netmask=255.255.255.0 gateway=211.189.20.1 dns=8.8.8.8 console=tty0 console=ttyS0,115200n8'