# Team Rules
### 1. 기본규칙
* 특이사항 발생시 당일회의 시작 30분 전까지 내용 공유

### 2. Issue 형식
* Issue Card
```js
### ISSUE
- Group: `client`
- Type: `feature`
- Detail: fix actions from 

````


### 3. 깃 브랜치 생성규칙
* feature/[#이슈번호]/[기능이름]
> FE 예시: feature/#11/login    
> BE 예시: feature/#21/logout    

* bugfix/[#이슈번호]/[기능이름]
> 예시: bugfix/#31/login    

### 4. 커밋 양식
* 동작 edit:기능/폴더명/파일명(확장자 제외)
> FE 예시: add edit: feature/component/login    
> BE 예시: fix edit: feature/controller/logout    

### 5. PR 제목형식
* [Client/Server/Database] / [#이슈번호] / [edit:수정한 파일명]
> FE 예시: [Client] / #11 / edit: login    
> BE 예시: [Server] / #24 / edit: logout    

* PR 내용은 Issue Card를 참고하여 작성할 것.

### 6. ESlint

```js

````

### 7. node, nvm version
* Node v14.16.0.
* NPM v6.14.11

### 8. File, Folder 