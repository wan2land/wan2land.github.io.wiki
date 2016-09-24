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
