# CentOS7 yum.repos.d 경로 변경

## 1. 개요  
CentOS 7에서 패키지를 설치시, 더 이상 기본 미러서버를 지원하지 않음
<br>이를 해결하기 위해 **국내 미러 서버**로 변경하는 절차가 기입되어 있음

## 2. 저장소 경로 변경  

### 2.1 `cd /etc/yum.repos.d > vi CentOS-Base.repo`  
  
[base]
<br>baseurl=http://mirror.kakao.com/centos/$releasever/os/$basearch/
<br>gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7

[extras]
<br>baseurl=http://mirror.kakao.com/centos/$releasever/extras/$basearch/
<br>gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7

[updates]
<br>baseurl=http://mirror.kakao.com/centos/$releasever/updates/$basearch/
<br>gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7

[centosplus]
<br>baseurl=http://mirror.kakao.com/centos/$releasever/centosplus/$basearch/
<br>gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7
## 3. 서버 재시작
  
