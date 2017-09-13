완두가 혼자서 보려고 정리중인 위키입니다.

## 목차

- [Bash Command](Bash-Command)
  - [Git](Git)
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
    - [PHP 최대 자식수 구하기](http://gafani.tistory.com/entry/PHPFPM-%EC%B5%9C%EB%8C%80-%EC%9E%90%EC%8B%9D-%EA%B0%9C%EC%88%98-%EA%B5%AC%ED%95%98%EA%B8%B0)

## Javascript

- Node
    - [Better local require() paths for Node.js](https://gist.github.com/branneman/8048520) -
 require('../../../../') 이런 코드가 가끔 존해하는데 해결하기 위한 좋은 방안들.
        - => 요즘에는 Webpack 사용하면 거의 해결되긴 합니다.
