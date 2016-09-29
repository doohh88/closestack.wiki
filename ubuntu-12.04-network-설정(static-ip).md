1) 네트워크 매니저 제거

sudo apt-get remove -y --purge network-manager

2) sudo vi /etc/network/interfaces 수정

auto lo

#iface lo inet loopback

auto eth0

iface eth0 inet static

  address 211.189.20.168

  netmask 255.255.255.0

  gateway 211.189.20.1

  dns-nameservers 8.8.8.8 8.8.4.4

3) 네트워크 재시작

sudo /etc/init.d/networking restart

