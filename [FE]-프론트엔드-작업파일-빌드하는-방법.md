1. sidedish-05 루트 폴더에서 FE 작업폴더로 이동

```
$ cd FE/sidedish/
```

2. 빌드파일 생성
* node, npm 깔려 있어야 합니다 

```
$ npx build
```

* 2번 명령어가 안되면 아래 명령어 입력

```
$ npm install
$ npm run build
```

3. 생성된 빌드파일 사용하기

- 빌드파일은 build 폴더에 생성됩니다.
- build 폴더에 있는 파일들을 가져다가 쓰면 됩니다. 