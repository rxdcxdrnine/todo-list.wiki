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
    {
      "columns": [
        {
          "id": 1,
          "columnName": "해야할 일",
          "count": 2,
          "cards": [
            {
                "id": 1,
                "title": "Java 공부하기",
                "content": "매주 1시간 동안 Java 책 읽기",
                "author": "web"
            },
            {
                "id": 2,
                "title": "JavaScript 공부하기",
                "content": "매주 1시간 동안 JavaScript 책 읽기",
                "author": "web"
            }
        ]
    }
    ```

</div>
</details>

<br/>

<details>
<summary>컬럼 추가하기</summary>
<div markdown="1">

<br/>

컬럼 이름과 함께 컬럼을 추가합니다.

- API Endpoint  
  `POST /columns`

- Request Body  
  ```json
  {
    "columnName": "하고 있는 일"
  }
  ```

- Success Response
  - Status: `201 CREATED`

</div>
</details>

<br/>

<details>
<summary>컬럼 삭제하기</summary>
<div markdown="1">

<br/>

컬럼 ID 로 컬럼을 삭제합니다.

- API Endpoint  
  `DELETE /columns/:id`

- Path Variable  
  Required: `id=[integer]`

- Success Response 
  - Status: `204 NO CONTENT`

</div>
</details>

<br/>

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
    "author": "web"
  }
  ```

- Success Response 
  - Status: `201 CREATED`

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
    "columnId": 1,
    "order": 1
  }
  ```

- Success Response 
  - Status: `201 CREATED`

</div>
</details>

<br/>

<details>
<summary>카드 업데이트하기</summary>
<div markdown="1">

<br/>

카드에서 제목, 내용 혹은 저자를 업데이트합니다.

- API Endpoint  
  `PUT /cards/:id`

- Path Variable  
  Required: `id=[integer]`

- Request Body
  ```json
  {
    "title": "TypeScript 공부하기",
    "content": "매주 1시간 동안 TypeScript 책 읽기",
    "author": "mobile"
  }
  ```

- Success Response 
  - Status: `200 OK`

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
      "hasNext": true,
      "data": [
        {
          "historyId": 6,
          "userName": "유저 이름",
          "columnName": "컬럼 이름",
          "title": "제목",
          "action": "DELETE",
          "createDateTime": "2022-04-13 00:55:59"
        },
        {
          "historyId": 5,
          "userName": "유저 이름",
          "columnName": "컬럼 이름",
          "title": "제목",
          "action": "UPDATE",
          "createDateTime": "2022-04-13 00:55:59",
          "fields": [
            {
              "modifiedFieldId": 2,
              "field": "TITLE",
              "oldValue": "제목",
              "newValue": "변경된 제목"
            },
            {
              "modifiedFieldId": 3,
              "field": "CONTENT",
              "oldValue": "내용",
              "newValue": "변경된 내용"
            },
            {
              "modifiedFieldId": 4,
              "field": "AUTHOR",
              "oldValue": "작성자",
              "newValue": "변경된 작성자"
            }
          ]
        },
        {
          "historyId": 4,
          "userName": "유저 이름",
          "columnName": "컬럼 이름",
          "title": "제목",
          "action": "MOVE",
          "createDateTime": "2022-04-13 00:55:59",
          "fields": [
            {
              "modifiedFieldId": 1,
              "field": "COLUMN",
              "oldValue": "컬럼 이름",
              "newValue": "이동한 컬럼 이름"
            }
          ]
        },
        {
          "historyId": 3,
          "userName": "유저 이름",
          "columnName": "컬럼 이름",
          "title": "제목",
          "action": "CREATE",
          "createDateTime": "2022-04-13 00:55:59"
        },
        {
          "historyId": 2,
          "userName": "유저 이름",
          "columnName": "컬럼 이름",
          "title": "제목",
          "action": "DELETE",
          "createDateTime": "2022-04-13 00:55:59"
        }
      ]
    }
    ```
    ** `field=["COULMN_NAME"|"CARD_NAME"]`  
    ** `action=["INSERT"|"MOVE"|"UPDATE"|"DELETE"]`

</div>
</details>

<br/>