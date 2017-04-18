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
