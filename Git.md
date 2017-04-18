## Git 내용이 깨졌을 때, 특정커밋으로 돌아가고자 할 때
 
각각 브랜치에서 다음 내용을 실행합니다.

```sh
git reset 5e5c201687a3500010d9e96a42cd34b99983a4c1
git reset —hard
```

## Git Stash Pop 사용하다가 충돌 났을 때

```sh
git commit -a -m WIP && git reset HEAD^ && git stash drop
```

## 반영된 브랜치 보기

```
git branch --merged webapp-develop -r
```

## 이미 반영된 리모트 브랜치 삭제하기

**반영된 브랜치 보기**의 응용

```
git branch --merged webapp-develop -r | grep origin/webapp-feature | while read line ; do git push origin --delete "${line:7}" ; done
```

## 최종 커밋을 취소하기

최종 커밋을 취소하는데, 워킹트리는 보존됩니다. 즉, commit hash만 알고 있으면 다시 돌아갈 수 있습니다.

```sh
git reset HEAD^
git reset HEAD~2 # 마지막 2개의 커밋을 취소
```
 