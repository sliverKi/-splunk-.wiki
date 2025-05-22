> Install docker
> > sudo yum update
sudo yum upgrade
sudo yum repolist

sudo yum -y install yum-utils
sudo yum -y install dnf-plugins-core
sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo

sudo yum -y install docker-ce docker-ce-cli containered.io docker-buildx-plugin docker-compose-plugin

### Check docker installed
------------------------------------------------------------------------------------------------------
docker --version
python --version
sudo systemctl start docker

### Root권한이 아닌 일반 사용자로 docker 관리
------------------------------------------------------------------------------------------------------
sudo groupadd docker (docker 설치하게 되면 자동으로 생성되어 있을 수 있음)

### docker 그룹에 사용자 추가
------------------------------------------------------------------------------------------------------
sudo usermod -aG docker $USER

### 그룹 변경사항 활성화
------------------------------------------------------------------------------------------------------

