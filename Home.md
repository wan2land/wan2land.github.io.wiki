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
 
## Nginx

**첨부파일에 PHP와 같은 스크립트 동작 막기**

```
location ~ files/(.+)\.php$ {
    return 403;
}
```

## PHP

- PHP 설정
    - [PHP 최대 프로세스 구하기](http://gafani.tistory.com/entry/PHPFPM-%EC%B5%9C%EB%8C%80-%EC%9E%90%EC%8B%9D-%EA%B0%9C%EC%88%98-%EA%B5%AC%ED%95%98%EA%B8%B0)
