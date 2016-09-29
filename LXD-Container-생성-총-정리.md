***
bridge Network 구성
* sudo apt-get install bridge-utils
* ./worker-bridge.sh

***
zfs fileSystem 설치
* apt-add-repository --yes ppa:zfs-native/stable
* apt-get update
* apt-get install ubuntu-zfs

***
lxd 설치
* sudo add-apt-repository ppa:ubuntu-lxc/lxd-stable
* sudo apt-get update
* sudo apt-get install lxd

***
lxd 완전삭제
* sudo apt-get purge --auto-remove lxd
* sudo apt-get purge --auto-remove lxc
* sudo deluser --remove-home lxd
* sudo groupdel lxd
* sudo rm -rf /var/lib/lxc

lxd 초기설정
* sudo lxd init
* Name of the storage backend to use (dir or zfs): zfs 
* Create a new ZFS pool (yes/no)? yes 
* Name of the new ZFS pool: lxd-loop 
* Would you like to use an existing block device (yes/no)? no //loopback device 사용
* Size in GB of the new loop device (1GB minimum): 100 //총용량
* Would you like LXD to be available over the network (yes/no) [default=no]? no
* Would you like stale cached images to be updated automatically? (yes/no) [default=yes]? yes
* Do you want to configure the LXD bridge (yes/no) [default=yes]? yes


설정 화면
* Would you like to setup a network bridge for LXD conttainers now? -> no
* Do you want to use an existing bridge? -> yes
* Bridge interface name: -> br0

***
Container 생성

생성
* lxc launch ubuntu: container_name

cpu
* lxc config set container_name limits.cpu 2

ram
* lxc config set container_name limits.memory 2GB

disk : disk configuration 사용하려면 zfs filesystem 이 설치되어있어야 함.
* lxc config device set container_name root size 20GB

Container 삭제
* lxc delete container_name
* lxc delete container_name --force

Container 시작 & 멈춤
* lxc start container_name
* lxc stop container_name

