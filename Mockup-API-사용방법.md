아래의 `db.json`, `routes.json` 소스를 동일한 이름의 파일로 같은 디렉토리에 추가해주세요.

그리고 아래와 같이 명령어를 입력하시면 [REST API 명세](https://github.com/rxdcxdrnine/todo-list/wiki/REST-API-%EB%AA%85%EC%84%B8)에 해당하는 API 요청을 목서버로 보낼 수 있습니다.

## command

```shell

# json-server 를 global module 로 설치하지 않은 경우 설치
npm i -g json-server

# json-server 로 mockup API 구성
json-server --watch db.json --routes routes.json --port 3000
```

위와 같은 명령으로 mockup 서버 실행 시, `http://localhost:3000/` 에 REST API 요청을 보낼 수 있습니다.  
예) `GET http://localhost:3000/columns`, `POST http://localhost:3000/cards`

** 주의!  
[REST API 명세](https://github.com/rxdcxdrnine/todo-list/wiki/REST-API-%EB%AA%85%EC%84%B8) 에 정의된 `POST`, `PUT`, `DELETE` 요청과 달리,  
해당 mockup API 는 `POST`, `PUT`, `DELETE` 로 요청 시, HTTP 응답의 body 에 추가/변경/삭제된 데이터가 추가됩니다.  
해당 데이터는 실제 어플리케이션 서버에서는 응답에 포함하지 않으므로, 무시하시면 됩니다.


## files

`db.json`

```json
{
  "columns": [
    {
      "id": 1,
      "columnName": "해야할 일",
      "count": 2,
      "cards": [
        {
            "cardId": 1,
            "title": "Java 공부하기",
            "content": "매주 1시간 동안 Java 책 읽기",
            "author": "web"
        },
        {
            "cardId": 2,
            "title": "JavaScript 공부하기",
            "content": "매주 1시간 동안 JavaScript 책 읽기",
            "author": "web"
        }
      ]
    },
    {
      "id": 2,
      "columnName": "하고 있는 일",
      "cards": [
        {
          "cardId": 1,
          "title": "Github 공부하기",
          "content": "매주 1시간 동안 Github 책 읽기",
          "author": "web"
        },
        {
          "cardId": 2,
          "title": "HTML/CSS 공부하기",
          "content": "매주 1시간 동안 HTML/CSS 책 읽기",
          "author": "web"
        }
      ]
    },
    {
      "id": 3,
      "column_name": "이미 한 일"
    }
  ],
  "cards": [],
  "history": [
    {
      "id": 4,
      "username": "sam",
      "cardName": "블로그에 포스팅할 것",
      "columnName": "해야할 일",
      "field": "",
      "oldValue": "",
      "action": "INSERT",
      "createdDate": "2022-04-06 15:00:00"
    },
    {
      "id": 3,
      "username": "sam",
      "cardName": "Github 공부하기",
      "columnName": "해야할 일",
      "field": "",
      "oldValue": "",
      "action": "DELETE",
      "createdDate": "2022-04-06 14:00:00"
    },
    {
      "id": 2,
      "username": "sam",
      "cardName": "HTML/CSS 공부하기",
      "columnName": "하고 있는 일",
      "field": "COLUMN_NAME",
      "oldValue": "해야할 일",
      "action": "MOVE",
      "createdDate": "2022-04-06 13:00:00"
    },
    {
      "id": 1,
      "username": "sam",
      "cardName": "HTML/CSS 공부하기",
      "columnName": "하고 있는 일",
      "field": "CARD_NAME",
      "oldValue": "JAVA ",
      "action": "UPDATE",
      "createdDate": "2022-04-06 12:00:00"
    }
  ]
}
```

`routes.json`
```json
{
  "/cards/:id/move": "/cards"
}
```