완두가 혼자서 보려고 정리중인 위키입니다.

## 목차

- [Bash Command](Bash-Command)
  - [Git](Git)
- [Node.js](Node.js)
- [MySQL](MySQL)


 ## 기타

### RabbytMQ

**사용자추가하기**

```
sudo rabbitmqctl add_user id password
sudo rabbitmqctl set_permissions -p / keep ".*" ".*" ".*"
```
 
**열려있는 포트 보기**

 ```
netstat -an | grep "LISTEN “
```

**현재사용중인 모든 포트 조회**

$ lsof -i -P | grep -i "listen"

http://khie74.tistory.com/1169521441



Iconv 사용법 (from, to )

iconv -c -f euc-kr -t utf-8 20131216.sql > 20131216_utf.sql




## Nginx

**첨부파일에 PHP와 같은 스크립트 동작 막기**

```
location ~ files/(.+)\.php$ {
    return 403;
}
```





nslookup을 통해 dns조회

nslookup -type=mx packtorymedi.com

nslookup

> set type=mx

> wani.kr


