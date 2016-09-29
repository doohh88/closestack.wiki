sudo apt-get update

sudo apt-get upgrade

sudo apt-get install openssh-server 

sudo vim /etc/ssh/sshd_config

Port 찾아서 (/ 누른후 Port 검색하면됨) 주석처리 (#) 되어있으면 그거 제거하고

원하는 포트번호로 변경

(ex)
######## Port 22 -> Port 4389


재시작

sudo /etc/init.d/ssh restart
