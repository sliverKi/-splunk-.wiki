# OS 디스크 파티션 재분배

## 1. 개요  
자동 파티션을 선택후 도커 컴포즈를 이용하여 Clustering 환경 구성시 일부 리눅스 명령(tar) 작동시 오류 발생,<br>
디스크 공간 부족으로 local 환경 속도가 더딤<br>

## 2. 수동 파티션 설정<br>
/boot-> 5ooMB, ext4 | 표준 파티션<br>
/home-> 14GB, ext4 | 표준 파티션<br>
/swap-> 4GB, ext4 | 표준 파티션<br>
/<br> 

## 3. 서버 확인
`df -h`  
