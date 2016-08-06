나의 첫 로그가 넘나 늦은 것에 대하여 오빠들에게 미안하무니당...

내가 참고한 사이트는 3개

* 제일 정석인 ubuntu document site

https://help.ubuntu.com/community/KVM/Installation

* 제일 처음에 검색했던 건데 알고보니 gui써야돼서 보다 만거

http://sharadchhetri.com/2014/10/09/install-kvm-kernel-based-virtual-machine-ubuntu-14-04-lts-desktop/

* 2번꺼 보다가 gui 안쓸라고 찾은

http://www.cyberciti.biz/faq/how-to-install-kvm-on-ubuntu-linux-14-04/

처음부터 제일 정석인 걸 봤으면 됐는데 그러지 않은 이유는
저기서 하라는대로 따라가다가 그룹에 유저를 추가하는 부분에서 14.04에 대해서는 어떻게 하라고 안나와있어서 멘붕을 겪다가 딴걸 찾았다.
하지만 결국 1번 docu대로 했다는...근데 이게 1번처럼해서 된건지 딴거때문에 된건지 모르겠는게
안되다가 갑자기 돼버려서ㅠㅠ흡 일단은 로그를 남긴다.


[ command 순서 ]

` 1. $ egrep -c '(vmx|svm)' /proc/cpuinfo`

 If 0 it means that your CPU doesn't support hardware virtualization.

 If 1 or more it does - but you still need to make sure that virtualization is enabled in the BIOS.

 라고 써있다. cpu가 가상화를 지원해주는지 안해주는지 보는 명령어. 나는 8이 출력되었으니 후자에 해당된다.


` 2. $ kvm-ok`

 kvm이 가능한지 출력해주는 명령어. docu에서 보면 

 You may see a message like "KVM acceleration can/can NOT be used". This is misleading and only means if KVM is

 *currently* available (i.e. "turned on"), *not* if it is supported.

 라고 나와있는데 나는 can be used라고 나와있어서 걍 넘겼음. can NOT be used는 가상화는 되는데 kvm이 안된다는 거 같당.


` 3. $ egrep -c ' lm ' /proc/cpuinfo`

 cpu 비트수 확인 명령어인디 64비트를 추천한다고 합니다. 32비트에서는 32비트 vm만 가능한디 64비트에서는 32비트 64비트 둘다 된다네용.

 x86_64 indicates a running 64-bit kernel. 

 If you use see i386, i486, i586 or i686, you're running a 32-bit kernel.

 출력에 따른 결과는 이러하답니다.


` 4. $ sudo apt-get install qemu-kvm libvirt-bin bridge-utils ubuntu-vm-builder`

 처음에 bridge-utils에서 s빼먹고 왜 안되냐고 혼자 화내고 ubuntu-vm-builder도 설치 안했었는데

 뭔가 저거 설치한 이후로 된거 같은.... 이름만 봐도 매우 중요해 보이는데 3번사이트에서 저거 안알랴줌(부들)


` 5. $ sudo virsh -c qemu:///system list`

 이 명령어를 쓰면 잘 설치됐는지 알 수 있다고 한다. 올바른 출력은

`  Id    Name                           State`

`----------------------------------------------------`

 요래나온다. 이렇게 안나오고 permission denied나 뭐 이런게 뜨면 

` 5-1. $ sudo chown root:libvirtd /dev/kvm`

 `5-2. $ rmmod kvm`

 `5-3. $ modprobe -a kvm`

 root권한을 주고 module을 지웠다가 다시 실행하면 된대여.


`  6. $ sudo apt-get install virt-manager`

 음... 이거는 gui로 사용하는 매니저라서... 깔지말지 하다가 그냥 괜히 안깔았다가 실패하기싫으니까 일단 깔아봄.


 이제 cent OS 해볼 차례

` 7-1. $ cd /var/lib/libvirt/boot/`

` 7-2. $ sudo wget http://mirrors.kernel.org/centos/7/isos/x86_64/CentOS-7-x86_64-Minimal-1511.iso`

 cent OS 이미지를 저기 디렉토리에 다운받는다.

 ls 치면 

`suyeon@suyeon-pc:/var/lib/libvirt/boot$ sudo ls`

`CentOS-7-x86_64-Minimal-1511.iso`

 요래됨. sudo 안치면 권한없대 ㅡㅡ 고작 ls가지구...ㅠ_ㅠ


` 8. $ sudo virt-install \`

`> --virt-type=kvm \`

`> --name centos7 \`

`> --ram 1024 \`

`> --vcpus=1 \`

`> --os-variant=rhel7 \`

`> --hvm \`

`> --cdrom=/var/lib/libvirt/boot/CentOS-7-x86_64-Minimal-1511.iso \`

`> --network network=default,model=virtio \`

`> --graphics vnc \`

`> --disk path=/var/lib/libvirt/images/centos7.img,size=20,bus=virtio `

> -x "console=ttyS0"

*수정 console로 접근하는 명령어
sudo virt-install --virt-type=kvm --name vm02 --ram 1024 --vcpus=1 --os-variant=rhel5 --hvm --graphics none --extra-args "console=ttyS0" --location /home/suyeon/iso/CentOS-7-x86_64-Minimal-1511.iso --disk path=/home/suyeon/images/vm02.img,size=20


 vm설치! 하면... 에러가 떴다... 저 명령어의 의미는 CentOS 7.x VM with 1GB RAM, 1 CPU core, and 20GB disk space 만드세요~
 에러는


` Starting install...`

 `Allocating 'centos7.img'     |  20 GB     00:00     `

 `ERROR    internal error: process exited while connecting to monitor: Could not access KVM kernel module: Permission denied`

 `failed to initialize KVM: Permission denied`

` Domain installation does not appear to have been successful.`

 `If it was, you can restart your domain by running:`

  `virsh --connect qemu:///system start centos7`

 `otherwise, please restart your installation.`

이렇게 났음. start centos해보라고 했었는데 저거 못읽고 뻘짓하다가 $ groups를 치면 나오는 유저에 kvm이 없어서 user를 추가함

(docu에서는 14.04에서는 하지 말라고 했었음. 필요없어서 그런듯?)

` suyeon@suyeon-pc:~$ sudo adduser ``id -un`` kvm`

 `Adding user ``suyeon' to group `kvm' ...`

 `Adding user suyeon to group kvm`

 `Done.`

 `suyeon@suyeon-pc:~$ sudo adduser `id -un` libvirtd`

 `The user `suyeon' is already a member of `libvirtd'.`


다음에 위에서 말했던 ubuntu-vm-builder깔고 나서 그룹 봤더니 kvm과 libvirtd가 추가됨.

` suyeon@suyeon-pc:~$ groups`

`suyeon adm cdrom sudo dip plugdev lpadmin sambashare kvm libvirtd`

그다음 재부팅 한다음에 virsh -c qemu:///system list로 리스트봤는데 centos가 없길래

install 을 다시 했는데, 

` Domain installation still in progress. You can reconnect to `

 `the console to complete the installation process.`

이미 되어있댄다. (내가 말한 지혼자 돼버렸다는 부분)

그래서 파이프 끊은다음에 다시 들어가서 확인했더니

` suyeon@suyeon-pc:~$ virsh -c qemu:///system list`

  `Id    Name                           State`

 `----------------------------------------------------`

  `2     centos7                        running`


잘됨^^^^^^^ 아무래도 ubuntu-vm-builder를 안깐것이 문제였던걸로 생각함.

정리가 안돼있지만 결론은 ubuntu-vm-builder를 처음부터 깔았으면 뻘짓을 덜하지 않았을까..생각!
-> 계속 해보니 원격접속을 끊었다가 연결하면 잘 생성되는걸로~~




***


-------------- network ----------------

` 1. $ sudo virsh net-list`

 network list 를 보는 명령어

 결과는

`  Name                 State      Autostart     Persistent`

 `----------------------------------------------------------`

  `default              active     yes           yes`

 요래나옴.


` 2. $ sudo virsh net-info default`

 net-info 네트워크이름 하면 그 정보를 보야줌

 예를들면

 ` Name:           default`

 `UUID:           70149041-b718-4969-8bf7-4ef84a8edf36`

 `Active:         yes`

 `Persistent:     yes`

 `Autostart:      yes`

 `Bridge:         virbr0`


` 3. $ sudo virsh net-dumpxml default`

 xml 포맷으로 보는...? 네트워크 잘 몰라서 ..모르겠지만 나중에 필요할거 같아서..

` <network>`

   `<name>default</name>`

   `<uuid>70149041-b718-4969-8bf7-4ef84a8edf36</uuid>`

   `<forward mode='nat'>`

     `<nat>`

       `<port start='1024' end='65535'/>`

     `</nat>`

   `</forward>`

   `<bridge name='virbr0' stp='on' delay='0'/>`

   `<ip address='192.168.122.1' netmask='255.255.255.0'>`

     `<dhcp>`

       `<range start='192.168.122.2' end='192.168.122.254'/>`

     `</dhcp>`

   `</ip>`

 `</network>`



* virsh 명령어들

http://www.cyberciti.biz/faq/linux-kvm-stop-start-guest-virtual-machine/

* vm 지우는 shell script 

http://grokbase.com/t/centos/centos/117bdnf9a7/deleting-a-kvm-virtual-machine-from-the-command-line

`#!/bin/bash`

`# Removes all KVM virtual machines from this host`

`# First destroy all running VMs`

`for i in $(virsh -q list | awk '{ print  }'); do`

`virsh destroy $i;`

`virsh undefine $i;`

`done;`

`# Next we delete their virtual disk images`

`rm -rf /var/lib/libvirt/images/*.img`

* virsh에서 지우기 

`sudo virsh --connect qemu:///system undefine vm_name`