
> ## 1. Install docker

sudo yum update<br>
sudo yum upgrade<br>
sudo yum repolist<br>

sudo yum -y install yum-utils<br>
sudo yum -y install dnf-plugins-core<br>
sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo<br>

sudo yum -y install docker-ce docker-ce-cli containered.io docker-buildx-plugin docker-compose-plugin<br>

> ## 2. Check docker installed

docker --version<br>
python --version<br>
sudo systemctl start docker

> ## 3. Root권한이 아닌 일반 사용자로 docker 관리

sudo groupadd docker <p>(docker 설치하게 되면 자동으로 생성되어 있을 수 있음)

> ## 4. docker 그룹에 사용자 추가

sudo usermod -aG docker $USER<br>

> ## 5. 그룹 변경사항 활성화

newgrp docker <p>(sudo 명령어 없이 docker 명령어 사용핳 수 있는지 테스트하고 넘어 갈 것)<br>
ex) docker images

