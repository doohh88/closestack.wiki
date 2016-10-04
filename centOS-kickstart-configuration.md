install

lang en_US

keyboard us

timezone Asia/Seoul

auth --useshadow --enablemd5

selinux --disabled

firewall --disabled

services --enabled=NetworkManager,sshd,chronyd

eula --agreed

ignoredisk --only-use=sda

reboot

bootloader --location=mbr

zerombr

clearpart --all --initlabel

part swap --recommended

part /boot --fstype xfs --size=200

part pv --size=1 --grow

volgroup rootvg pv

logvol / --fstype xfs --name=lv --vgname=rootvg --size=1 --grow


rootpw "12345"

user --groups=vm --homedir=/home/vm --name=vm --password="12345" --gecos="vm"

repo --name=base --baseurl=http://mirror.cogentco.com/pub/linux/centos/7/os/x86_64/

url --url="http://mirror.cogentco.com/pub/linux/centos/7/os/x86_64/"

%packages --ignoremissing

@base

@core

chrony

yum-cron

vim

salt-minion

%end
