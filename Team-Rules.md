# Team Rules
### 1. 기본규칙
* 특이사항 발생시 팀원들이 알 수 있도록 당일 회의시작 30분 전까지 팀장에게 알립니다.

### 2. Issue Card 형식
````
## Fill the title according to the below form
[Client/Server/Database] / [#이슈번호] / edit: [수정한 파일명]

## ISSUE
* Group: client, server, database
* Type: add, fix, delete
* Detail: fix actions from group

## TODO
- [x] Job1
- [x] Job2
- [x] Job3

## Estimated time
> Pick one of the below
> 0.5h / 1h / 1.5h / 2h / 2.5h / 3h

## Labels
Estimated time: E: 1h
Group : client, server
Sprint: Sprint__NUMBER__
Urgency: High, Middle, Low


````


### 3. 깃 브랜치 생성규칙
* feature/#[이슈번호]-[기능이름]
> 예시1: feature/#11-login    
> 예시2: feature/#21-logout    

* bugfix/#[이슈번호]/[기능이름]
> 예시: bugfix/#31/login    

### 4. 커밋 작성규칙
* [동작] #[이슈번호] - [내용]
> 예시1: Add #11 - edit: login    
> 예시2: Fix #24 - edit: logout    

### 5. PR 제목형식
* [Client/Server/Database] / [#이슈번호] / edit: [수정한 파일명]
> FE 예시: [Client] / #11 / edit: login    
> BE 예시: [Server] / #24 / edit: logout    

* PR 내용은 Issue Card를 참고하여 작성합니다.

### 6. ESlint
**Client Eslint, prettier settings**    
devDependncy로 node packages를 설치해야 합니다.    
````
npm install prettier --save-dev
npm install eslint-config-prettier --save-dev
npm install eslint-plugin-prettier --save-dev
````
    
package.json의 eslintConfig와 prettierrc.json이 아래내용과 일치하는지 확인합니다.    
```js
// package.json
{
  "extends": [
    "react-app",
    "plugin:prettier/recommend"
 ]
}

// .prettierrc.json
{
  "singleQuote": false,
  "semi": true,
  "useTabs": false,
  "tabWidth": 2,
  "trailingComma": "all",
  "printWidth": 80
}

// VSCode settings.json
{
    "editor.codeActionsOnSave": {
        "source.fixAll.eslint": true,
        "source.fixAll": true,
    },
    "editor.formatOnSave": true,
    // ESLint, Prettier의 Autofix on Save가 작동하지 않으면,
    // 다음 코드를 입력하여 Formatter를 Prettier로 설정해야 한다.
    "editor.defaultFormatter": "esbenp.prettier-vscode",
}
````
### 7. FontAwesome
 Redux로 제작 된 client에서 font를 보기 위해 client폴더에 아래 명령어로 설치해줘야합니다.

```js
  npm i --save @fortawesome/fontawesome-svg-core
  npm install --save @fortawesome/free-solid-svg-icons
  npm install --save @fortawesome/react-fontawesome

 //Optional
  npm install --save @fortawesome/free-brands-svg-icons
  npm install --save @fortawesome/free-regular-svg-icons
```
그 다음, package.json에 다음과 같은 내용이 추가 되어있는지 확인합니다.

```js
"dependencies": {
    "@fortawesome/fontawesome-svg-core": "^1.2.35",
    "@fortawesome/free-brands-svg-icons": "^5.15.3",
    "@fortawesome/free-regular-svg-icons": "^5.15.3",
    "@fortawesome/free-solid-svg-icons": "^5.15.3",
    "@fortawesome/react-fontawesome": "^0.1.14",
``` 
**FontAwesome 적용방법**
    [How to using FontAwesome?](https://fontawesome.com/how-to-use/on-the-web/using-with/react)

### 8. 케로셀()
client에서 케로셀 기능이 구현되었습니다. Client에서 npm start를 하셔서 확인하실 경우 아래의 라이브러리를 설치해줘야합니다.
```js
npm install react-transition-group --save
```

### 8. node, nvm version
* Node v14.16.0.
* NPM v7.6.3