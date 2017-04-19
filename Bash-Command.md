## 네트워크

### Outbound IP 확인하기

```sh
curl canhazip.com
```

출처 : http://serverfault.com/questions/480855/amazon-ec2-elastic-ip-outbound-ip

### 열려있는 포트 확인
 
```sh
netstat -an | grep "LISTEN "
```

### 현재사용중인 모든 포트 조회

```sh
lsof -i -P | grep -i "listen"
```

출처 : http://khie74.tistory.com/1169521441
 
### DNS 조회하기

```sh
nslookup -type=mx packtorymedi.com
# 또는
nslookup
> set type=mx
> wani.kr
 ```

## 보안

### 비밀번호 자꾸 바꾸라고 해서 짜증날 때 (주의해서 사용할 것!)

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

 ## 파일시스템

### 현재 경로 내에서 심볼링 링크 찾기

```sh
find . -type l -ls
```

### 본문 내용 포함 파일 찾기

```sh
find . -type file -name '*.php' | xargs grep "Blabla" | more
```

### 시간순 정렬

```sh
ls -latr
```

## 패키지매니저
 
### 패키지 조회 및 패키지 삭제
 
```sh
apt-get remove --purge *
dpkg -l | grep *
 
```
 
## 기타

### top에서 메모리 순으로 정렬하기

```sh
top

```

`Shift + f`를 누르면 정렬 메뉴가 나옵니다. 정렬할 값을 선택하고 s누르고 q누르면 세팅이 저장됩니다.

### iconv 기본 사용법

```
iconv -c -f euc-kr -t utf-8 20131216.sql > 20131216_utf.sql
 ```
