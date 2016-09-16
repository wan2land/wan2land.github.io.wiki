개발 정리용 위키.

## Outbound IP 확인하기

```sh
curl canhazip.com
```

출처 : http://serverfault.com/questions/480855/amazon-ec2-elastic-ip-outbound-ip

## 비밀번호 자꾸 바꾸라고 해서 짜증날 때

보통은 비밀번호보다는 `id_rsa`를 통해서 접속하기 때문에 비밀번호는 거의 사용하지 않습니다. ~~`sudo`할때나 사용하지..~~

```sh
chage -l username
```

여기서 password expired 가 never가 아니고 날짜로 박혀있으면 그 날짜가 되면 비밀번호 바꾸라고 합니다. 바꿔줍시다.

```sh
sudo chage username
```

여기서

```
Maximum Password Age [90]: 99999
```

라는 질문을 물어볼때 위와 같이 **99999**를 입력합시다.

참고 : http://www.cyberciti.biz/tips/setting-off-password-aging-expiration.html



## 이 아래는 다른 잡필기 문서에서 그냥 복붙해온내용 (정리필요)

$ wget https://nodejs.org/dist/v5.6.0/node-v5.6.0.tar.gz
$ tar xzf node-v…
$ mkdir packages

sudo curl http://linuxsoft.cern.ch/cern/scl/slc6-scl.repo > /etc/yum.repos.d/slc6-scl.repo
sudo rpm --import http://ftp.mirrorservice.org/sites/ftp.scientificlinux.org/linux/scientific/51/i386/RPM-GPG-KEYs/RPM-GPG-KEY-cern
sudo yum install -y devtoolset-3

http://krisreeves.com/code/compile-node-js-4-0-on-centos-6/

$ curl http://linuxsoft.cern.ch/cern/scl/slc6-scl.repo > /etc/yum.repos.d/slc6-scl.repo
$ sudo yum install gcc gcc-c++ make
$ ./configure —prefix=/home/gameshuttle/packages


## 현재 경로 내에서 심볼링 링크 찾기

find . -type l -ls

## 시간순 정렬

ls -latr (시간순정렬)

## http 헷갈리는거

401 Unauthorized : 인증되지 않은 사용자.
403 Forbidden :  인증은 도었으나 권한이 없는 사용자.

인증(Authentication), 권한부여(Authorization) 두가지를 구분해야함.

https://help.github.com/articles/searching-issues/
이거 활용하면 CI로 사용할 수 있을 듯..

## El Captitan

Port forwarding
http://abetobing.com/blog/port-forwarding-mac-os-yosemite-81.html

## 개발일지

PHP Errorlog 안켜지면..
/etc/php5/fpm/conf.d/mysite.ini열고

display_errors = Off
error_log = /var/log/php_errors.log

추가하고..
/etc/php5/fpm/pool.d/www.conf 에서
user, group 확인하고..

chown www-data:www-data php_errors.log
로 변경.

끗.


apt-get 의존성
http://www.ubuntu-kr.org/viewtopic.php?p=93848

의존성 문제로 깨질때 aptitude는 최고의 도구가 될 수 있음.
http://www.ubuntu-kr.org/viewtopic.php?p=116843


Ubuntu에 노드 최신버전
http://slopjong.de/2012/10/31/how-to-install-the-latest-nodejs-in-ubuntu/
 
 
RabbytMq 사용자 추가
sudo rabbitmqctl add_user id password
sudo rabbitmqctl set_permissions -p / keep ".*" ".*" ".*"
 
 
mysql 5.6 upgrade
http://kwonnam.pe.kr/wiki/database/mysql/5.6
 
apt-get 저장소 파일
http://webdir.tistory.com/201
sudo vi /etc/apt/sources.list
 
 
http://stackoverflow.com/questions/4407631/is-there-windows-system-event-on-active-window-changed
 
현재사용중인 모든 포트 조회
$ lsof -i -P | grep -i "listen"
http://khie74.tistory.com/1169521441
 
 
## OSX PHP55 + pthread
$ brew install php55 --with-fpm --with-thread-safety --without-apache --without-pear
 
ssh key사용하기
ssh -i xignify_key.pem ubuntu@54.213.25.176
http://ec2-54-213-25-176.us-west-2.compute.amazonaws.com/
 
Linux에서 패키지 조회 및 패키지 삭제
 
$ apt-get remove --purge *
$ dpkg -l | grep *
 
 
## School Server Init
 
$ apt-get install python-software-properties
$ add-apt-repository ppa:ondrej/php5
$ apt-get update
$ apt-get upgrade
$ apt-get install nginx
$ apt-get install php5-fpm php5-cli php5-cgi
$ service nginx start
$ apt-get install php5-mysql
 
 
Iconv 사용법 (from, to )
iconv -c -f euc-kr -t utf-8 20131216.sql > 20131216_utf.sql
 
 
composer update가 먹통인경우
가끔 git에 push하자마자 제대로 패키지를 못불러올 경우 내 컴퓨터에 있는 패키지 정보를 갱신해준다.
$ composer show wan2land/wandu-core
 
nslookup을 통해 dns조회
nslookup -type=mx packtorymedi.com
nslookup
> set type=mx
> wani.kr
 
 
git 충돌방지를 위한 Unicode 설정 (OSX와Linux한글 호환문제)
 
$ git config --global core.precomposeunicode true
 
 
웹트래픽 측정 툴 Siege (시즈)
 
You can check whether this is a problem with netstat:
 
    # sysctl net.inet.tcp.msl
    net.inet.tcp.msl: 15000
 
    # sudo sysctl -w net.inet.tcp.msl=1000
    net.inet.tcp.msl: 15000 -> 1000
 
Run siege.config to create the ~/.siegerc config file.
==> Summary
 
우분투 서버 설정 관리자 좀더 안전하게 사용하기
 
http://www.blacky.co.kr/wordpress/2011/04/01/%EC%9A%B0%EB%B6%84%ED%88%AC-%EC%84%9C%EB%B2%84%EB%A5%BC-%EC%A2%80-%EB%8D%94-%EC%95%88%EC%A0%84%ED%95%98%EA%B2%8C-%EB%A7%8C%EB%93%A4%EA%B8%B0/
 
 
 
서버 모니터링
메모리
watch -n 5 free -m
-> ddhttp://whatwant.tistory.com/371
 
서버 Sudo에서 비밀번호 입력없이 특정유저 사용하기
 
http://whatwant.tistory.com/422
 
wan2land ALL = NOPASSWD: /usr/sbin/service
-> wan2land에게 비밀번호 없이 사용하게 하는 명령어는 service임 라는 뜻.
 
웹서버 스트레스 체크하기
 
http://blog.naver.com/PostView.nhn?blogId=miniri0&logNo=120145728060
 
MySQL timestamp가지고 놀기
 
MySQL
CREATE TABLE foo (
    `creation_time`     DATETIME DEFAULT CURRENT_TIMESTAMP,
    `modification_time` DATETIME ON UPDATE CURRENT_TIMESTAMP
)
 
brew Tap 파일 위치
 
cd /usr/local/Library/Taps/josegonzalez-php
$ ln -s Formula/* .
 
 
git pull 하는 과정에서 충돌이 났는데 특정 파일이 생성되서 충돌된 경우
git clean  -d  -fx ""
 
git Push 했는데 취소하고 싶은경우
 
커밋을 잘못했는데 push까지 한 경우!!(branch name = develop)
 
1.
git reset HEAD^ : 최종 커밋을 취소. 워킹트리는 보존됨.
git reset HEAD~2 : 마지막 2개의 커밋을 취소. 워킹트리는 보존됨.
 
 
참고1 : http://whiteship.me/?p=13516 (자세한 설명)
참고2 : http://ecogeo.tistory.com/276 (더 많은 복구 명령어)
 
열려있는 포트 확인
 
netstat -an | grep "LISTEN “
 
권한 문제로 제대로 launchctl이 안된다면?
 
$ sudo chown root ~~~
$ sudo chmod 0644 ~~~
 
Git 내용이 깨졌을 때 특정커밋으로 돌아가고자 할대.
 
각각 브랜치에서 다음 내용을 실행한다.
$ git reset 5e5c201687a3500010d9e96a42cd34b99983a4c1
$ git reset —hard
 
 
 
apt-get(Advanced Packaging Tool)은 우분투(Ubuntu)를 포함안 데비안(Debian)계열의 리눅스에서 쓰이는 팩키지 관리 명령어 도구입니다. 우분투에는 GUI로 되어 있는시냅틱 꾸러미 관리자도 있기는 하지만 이런 저런 개발관련 패키지를 설치할 때는 커맨드기반인 apt-get이 더 편하기도 합니다. sudo는 superuser권한으로 실행하기 위함입니다.
 
 
 
패키지 인덱스 인덱스 정보를 업데이트 : apt-get은 인덱스를 가지고 있는데 이 인덱스는 /etc/apt/sources.list에 있습니다. 이곳에 저장된 저장소에서 사용할 패키지의 정보를 얻습니다. 
sudo apt-get update
 
설치된 패키지 업그래이드 : 설치되어 있는 패키지를 모두 새버전으로 업그래이드 합니다.
sudo apt-get upgrade
의존성검사하며 설치하기
sudo apt-get dist-upgrade
 
패키지 설치
sudo apt-get install 패키지이름
 
패키지 재설치
apt-get --reinstall install 패키지이름
 
패키지 삭제 : 설정파일은 지우지 않음
sudo apt-get remove 패키지이름
설정파일까지 모두 지움
sudo apt-get --purge remove 패키지이름
 
패키지 소스코드 다운로드
sudo apt-get source 패키지이름
 
위에서 받은 소스코드를 의존성있게 빌드
sudo apt-get build-dep 패키지이름
 
패키지 검색
sudo apt-cache  search 패키지이름
 
패키지 정보 보기
sudo apt-cache show 패키지이름
 
apt를 이용해서 설치된 deb패키지는 /var/cache/apt/archive/ 에 설치가 됩니다.
 
 
IPTABLES 정책
 
 
열고 닫고
 
포트 열려있는것 확인
 
netstat -an | grep "LISTEN “




// Nginx
첨부파일에 php파일 올렸을 때 대비.
    location ~ files/(.+)\.php$ {
        return 403;
    }



error_reporting(E_ALL);
ini_set('display_errors', 1);


# 개발일지??

apt-get 의존성
http://www.ubuntu-kr.org/viewtopic.php?p=93848

의존성 문제로 깨질때 aptitude는 최고의 도구가 될 수 있음.
http://www.ubuntu-kr.org/viewtopic.php?p=116843


Ubuntu에 노드 최신버전

http://slopjong.de/2012/10/31/how-to-install-the-latest-nodejs-in-ubuntu/





RabbytMq 사용자 추가

sudo rabbitmqctl add_user id password

sudo rabbitmqctl set_permissions -p / keep ".*" ".*" ".*"





mysql 5.6 upgrade

http://kwonnam.pe.kr/wiki/database/mysql/5.6



apt-get 저장소 파일

http://webdir.tistory.com/201

sudo vi /etc/apt/sources.list





http://stackoverflow.com/questions/4407631/is-there-windows-system-event-on-active-window-changed



현재사용중인 모든 포트 조회

$ lsof -i -P | grep -i "listen"

http://khie74.tistory.com/1169521441





## OSX PHP55 + pthread

$ brew install php55 --with-fpm --with-thread-safety --without-apache --without-pear



ssh key사용하기

ssh -i xignify_key.pem ubuntu@54.213.25.176

http://ec2-54-213-25-176.us-west-2.compute.amazonaws.com/



Linux에서 패키지 조회 및 패키지 삭제



$ apt-get remove --purge *

$ dpkg -l | grep *





## School Server Init



$ apt-get install python-software-properties

$ add-apt-repository ppa:ondrej/php5

$ apt-get update

$ apt-get upgrade

$ apt-get install nginx

$ apt-get install php5-fpm php5-cli php5-cgi

$ service nginx start

$ apt-get install php5-mysql





Iconv 사용법 (from, to )

iconv -c -f euc-kr -t utf-8 20131216.sql > 20131216_utf.sql





composer update가 먹통인경우

가끔 git에 push하자마자 제대로 패키지를 못불러올 경우 내 컴퓨터에 있는 패키지 정보를 갱신해준다.

$ composer show wan2land/wandu-core



nslookup을 통해 dns조회

nslookup -type=mx packtorymedi.com

nslookup

> set type=mx

> wani.kr





git 충돌방지를 위한 Unicode 설정 (OSX와Linux한글 호환문제)



$ git config --global core.precomposeunicode true





웹트래픽 측정 툴 Siege (시즈)



You can check whether this is a problem with netstat:



    # sysctl net.inet.tcp.msl

    net.inet.tcp.msl: 15000



    # sudo sysctl -w net.inet.tcp.msl=1000

    net.inet.tcp.msl: 15000 -> 1000



Run siege.config to create the ~/.siegerc config file.

==> Summary



우분투 서버 설정 관리자 좀더 안전하게 사용하기



http://www.blacky.co.kr/wordpress/2011/04/01/%EC%9A%B0%EB%B6%84%ED%88%AC-%EC%84%9C%EB%B2%84%EB%A5%BC-%EC%A2%80-%EB%8D%94-%EC%95%88%EC%A0%84%ED%95%98%EA%B2%8C-%EB%A7%8C%EB%93%A4%EA%B8%B0/







서버 모니터링

메모리

watch -n 5 free -m

-> ddhttp://whatwant.tistory.com/371



서버 Sudo에서 비밀번호 입력없이 특정유저 사용하기



http://whatwant.tistory.com/422



wan2land ALL = NOPASSWD: /usr/sbin/service

-> wan2land에게 비밀번호 없이 사용하게 하는 명령어는 service임 라는 뜻.



웹서버 스트레스 체크하기



http://blog.naver.com/PostView.nhn?blogId=miniri0&logNo=120145728060



MySQL timestamp가지고 놀기



MySQL

CREATE TABLE foo (

    `creation_time`     DATETIME DEFAULT CURRENT_TIMESTAMP,

    `modification_time` DATETIME ON UPDATE CURRENT_TIMESTAMP

)



brew Tap 파일 위치



cd /usr/local/Library/Taps/josegonzalez-php

$ ln -s Formula/* .





git .gitignore에 파일 추가 후 추가된 파일 지우기



 git rm -r --cached . 

 git add .



git 마지막 커밋에 다시 커밋하기

git commit --amend



git pull 하는 과정에서 충돌이 났는데 특정 파일이 생성되서 충돌된 경우

git clean  -d  -fx ""



git Push 했는데 취소하고 싶은경우



커밋을 잘못했는데 push까지 한 경우!!(branch name = develop)



1.

git reset HEAD^ : 최종 커밋을 취소. 워킹트리는 보존됨.

git reset HEAD~2 : 마지막 2개의 커밋을 취소. 워킹트리는 보존됨.





참고1 : http://whiteship.me/?p=13516 (자세한 설명)

참고2 : http://ecogeo.tistory.com/276 (더 많은 복구 명령어)



열려있는 포트 확인



netstat -an | grep "LISTEN “



권한 문제로 제대로 launchctl이 안된다면?



$ sudo chown root ~~~

$ sudo chmod 0644 ~~~



Git 내용이 깨졌을 때 특정커밋으로 돌아가고자 할대.



각각 브랜치에서 다음 내용을 실행한다.

$ git reset 5e5c201687a3500010d9e96a42cd34b99983a4c1

$ git reset —hard







apt-get(Advanced Packaging Tool)은 우분투(Ubuntu)를 포함안 데비안(Debian)계열의 리눅스에서 쓰이는 팩키지 관리 명령어 도구입니다. 우분투에는 GUI로 되어 있는시냅틱 꾸러미 관리자도 있기는 하지만 이런 저런 개발관련 패키지를 설치할 때는 커맨드기반인 apt-get이 더 편하기도 합니다. sudo는 superuser권한으로 실행하기 위함입니다.







패키지 인덱스 인덱스 정보를 업데이트 : apt-get은 인덱스를 가지고 있는데 이 인덱스는 /etc/apt/sources.list에 있습니다. 이곳에 저장된 저장소에서 사용할 패키지의 정보를 얻습니다. 

sudo apt-get update



설치된 패키지 업그래이드 : 설치되어 있는 패키지를 모두 새버전으로 업그래이드 합니다.

sudo apt-get upgrade

의존성검사하며 설치하기

sudo apt-get dist-upgrade



패키지 설치

sudo apt-get install 패키지이름



패키지 재설치

apt-get --reinstall install 패키지이름



패키지 삭제 : 설정파일은 지우지 않음

sudo apt-get remove 패키지이름

설정파일까지 모두 지움

sudo apt-get --purge remove 패키지이름



패키지 소스코드 다운로드

sudo apt-get source 패키지이름



위에서 받은 소스코드를 의존성있게 빌드

sudo apt-get build-dep 패키지이름



패키지 검색

sudo apt-cache  search 패키지이름



패키지 정보 보기

sudo apt-cache show 패키지이름



apt를 이용해서 설치된 deb패키지는 /var/cache/apt/archive/ 에 설치가 됩니다.

