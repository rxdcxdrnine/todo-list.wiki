아래 문서를 보고 참고하여 API 명세를 작성했습니다.

[https://gist.github.com/iros/3426278](https://gist.github.com/iros/3426278)  
[https://swagger.io/specification/](https://swagger.io/specification/)


## Columns

<details>
<summary>컬럼 조회하기</summary>
<div markdown="1">

<br/>

컬럼과 함께 컬럼 내부의 카드를 함께 조회합니다.

- API Endpoint  
  `GET /columns`

- Success Response
  - Status: `200` OK
  - Contents
    ```json
    [
      {
        "columnId": 1,
        "columnName": "해야할 일",
        "cards": [
          {
            "cardId": 1,
            "title": "TODO LIST 만들기",
            "content": "매주 1시간 동안 TODO LIST 작성하기",
            "author": "작성자",
            "createdDateTime": "2022-04-06 00:00:00"
          }
        ]
      },
      {
        "columnId": 2,
        "columnName": "하고 있는 일",
        "cards": [
          {
            "cardId": 4,
            "title": "HTML/CSS 공부하기",
            "content": "매주 1시간 동안 HTML/CSS 책 읽기",
            "author": "작성자",
            "createdDateTime": "2022-04-06 00:00:00"
          },
          {
            "cardId": 3,
            "title": "SQL 공부하기",
            "content": "매주 1시간 동안 SQL 책 읽기",
            "author": "작성자",
            "createdDateTime": "2022-04-06 00:00:00"
          }
        ]
      },
      {
        "columnId": 3,
        "columnName": "완성한 일"
      }
    ]
    ```

</div>
</details>

## Cards

<details>
<summary>카드 추가하기</summary>
<div markdown="1">

<br/>

카드에 들어갈 제목, 내용과 함께 카드를 추가합니다.

- API Endpoint  
  `POST /cards`

- Request Body
  ```json
  {
    "columnId": 1,
    "title": "HTML/CSS 공부하기",
    "content": "매주 1시간 동안 HTML/CSS 책 읽기",
    "author": "web",
    "nextId": null
  }
  ```

- Success Response 
  - Status: `201 CREATED`
  - Contents:
    ```json
    {
      "historyId": 1,
      "userName": "관리자",
      "columnName": "해야할 일",
      "title": "TypeScript 공부하기",
      "action": "CREATE",
      "createDateTime": "2022-04-06 00:00:00"
    }
    ```

</div>
</details>

<br/>

<details>
<summary>카드 이동하기</summary>
<div markdown="1">

<br/>

카드가 이동할 컬럼 ID 와 순서를 지정해 카드를 이동합니다. 

- API Endpoint  
  `PUT /cards/:id/move`

- Path Variable  
  Required: `id=[integer]`

- Request Body
  ```json
  {
    "columnId": 2,
    "nextId": null
  }
  ```

- Success Response 
  - Status: `201 CREATED`
  - Content
    ```json
      {
      "historyId": 2,
      "userName": "관리자",
      "columnName": "하고있는 일",
      "title": "TypeScript 공부하기",
      "action": "MOVE",
      "createDateTime": "2022-04-06 00:00:00",
      "fields": [
        {
          "modifiedFieldId": 1,
          "field": "COLUMN",
          "oldValue": "해야할 일",
          "newValue": "하고있는 일"
        }
      ]
    }
    ```

</div>
</details>

<br/>

<details>
<summary>카드 업데이트하기</summary>
<div markdown="1">

<br/>

카드에서 제목, 내용 혹은 저자를 업데이트합니다.

- API Endpoint  
  `PATCH /cards/:id`

- Path Variable  
  Required: `id=[integer]`

- Request Body
  ```json
  {
    "author": "관리자",
    "content": "Rust 공부하기",
    "title": "매주 1시간 동안 Rust 책 읽기"
  }
  ```

- Success Response 
  - Status: `200 OK`
  - Content
    ```json
    {
    "historyId": 3,
    "userName": "관리자",
    "columnName": "하고있는 일",
    "title": "매주 1시간 동안 Rust 책 읽기",
    "action": "UPDATE",
    "createDateTime": "2022-04-06 00:00:00",
    "fields": [
      {
        "modifiedFieldId": 2,
        "field": "TITLE",
        "oldValue": "TypeScript 공부하기",
        "newValue": "매주 1시간 동안 Rust 책 읽기"
      },
      {
        "modifiedFieldId": 3,
        "field": "CONTENT",
        "oldValue": "매주 1시간 동안 TypeScript 책 읽기",
        "newValue": "Rust 공부하기"
      }
    ]
  }
  ```

</div>
</details>

<br/>

<details>
<summary>카드 삭제하기</summary>
<div markdown="1">

<br/>

카드 ID 로 카드를 삭제합니다.

- API Endpoint  
  `DELETE /cards/:id`

- Path Variable  
  Required: `id=[integer]`

- Success Response 
  - Status: `204 NO CONTENT`
  - Content
    ```json
    {
      "historyId": 4,
      "userName": "관리자",
      "columnName": "해야할 일",
      "title": "TypeScript 공부하기",
      "action": "DELETE",
      "createDateTime": "2022-04-06 00:00:00"
    }
    ```

</div>
</details>

<br/>

## Histories

<details>
<summary>활동기록 조회하기</summary>
<div markdown="1">

<br/>

- API Endpoint  
  `GET /histories`

- Request Parameter  
  Optional: `page=[integer], size=[integer]`

- Success Response 
  - Status: `200 OK`
  - Contents
    ```json
    {
      "hasNext": false,
      "data": [
        {
          "historyId": 4,
          "userName": "관리자",
          "columnName": "해야할 일",
          "title": "TypeScript 공부하기",
          "action": "DELETE",
          "createDateTime": "2022-04-06 00:00:00"
        },
        {
          "historyId": 3,
          "userName": "관리자",
          "columnName": "하고있는 일",
          "title": "매주 1시간 동안 Rust 책 읽기",
          "action": "UPDATE",
          "createDateTime": "2022-04-06 00:00:00",
          "fields": [
            {
              "modifiedFieldId": 2,
              "field": "TITLE",
              "oldValue": "TypeScript 공부하기",
              "newValue": "매주 1시간 동안 Rust 책 읽기"
            },
            {
              "modifiedFieldId": 3,
              "field": "CONTENT",
              "oldValue": "매주 1시간 동안 TypeScript 책 읽기",
              "newValue": "Rust 공부하기"
            }
          ]
        },
        {
          "historyId": 2,
          "userName": "관리자",
          "columnName": "하고있는 일",
          "title": "TypeScript 공부하기",
          "action": "MOVE",
          "createDateTime": "2022-04-06 00:00:00",
          "fields": [
            {
              "modifiedFieldId": 1,
              "field": "COLUMN",
              "oldValue": "해야할 일",
              "newValue": "하고있는 일"
            }
          ]
        },
        {
          "historyId": 1,
          "userName": "관리자",
          "columnName": "해야할 일",
          "title": "TypeScript 공부하기",
          "action": "CREATE",
          "createDateTime": "2022-04-06 00:00:00"
        }
      ]
    }
    ```
    ** `field=["COLUMN"|"TITLE"|"CONTENT"|"AUTHOR"]`  
    ** `action=["INSERT"|"MOVE"|"UPDATE"|"DELETE"]`

</div>
</details>

<br/>