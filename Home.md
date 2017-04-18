완두가 혼자서 보려고 정리중인 위키입니다.

## 목차

- [Bash Command](Bash-Command)
  - [Git](Git)
- [Node.js](Node.js)
- [MySQL](MySQL)


 ## 이 하위는 미정리 항목들입니다.

### RabbytMQ

**사용자추가하기**

```
sudo rabbitmqctl add_user id password
sudo rabbitmqctl set_permissions -p / keep ".*" ".*" ".*"
```
 
 ```
netstat -an | grep "LISTEN “
```



현재사용중인 모든 포트 조회

$ lsof -i -P | grep -i "listen"

http://khie74.tistory.com/1169521441



Iconv 사용법 (from, to )

iconv -c -f euc-kr -t utf-8 20131216.sql > 20131216_utf.sql




nslookup을 통해 dns조회

nslookup -type=mx packtorymedi.com

nslookup

> set type=mx

> wani.kr



git .gitignore에 파일 추가 후 추가된 파일 지우기



 git rm -r --cached . 

 git add .



git 마지막 커밋에 다시 커밋하기

git commit --amend



git pull 하는 과정에서 충돌이 났는데 특정 파일이 생성되서 충돌된 경우

git clean  -d  -fx ""



git Push 했는데 취소하고 싶은경우



커밋을 잘못했는데 push까지 한 경우!!(branch name = develop)


