## 반영된 브랜치 보기

```
git branch --merged webapp-develop -r
```

## 이미 반영된 리모트 브랜치 삭제하기

**반영된 브랜치 보기**의 응용

```
git branch --merged webapp-develop -r | grep origin/webapp-feature | while read line ; do git push origin --delete "${line:7}" ; done
```
