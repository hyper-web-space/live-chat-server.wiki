# 과거 채팅 불러오기

GET `/chats/{chatRoomId}`

## 파라미터
|파라미터|타입|
|------|---|
|offset|number|
|limit|number|

## 응답
```json
[
  {
    sender: 'string',
    contents: 'string',
    messageTimestamp: 'timestamp' (utc-0, yyyy-MM-dd HH:mm:ss.SSS)
  },
  ...
]
```

# 채팅방 만들기

POST `/chatrooms`

## Body
|이름|데이터 타입|설명|
|--|--|--|
|name|string|채팅방 이름|
|password|string(optional)|비밀번호, 없으면 공개방|

# 채팅방 목록 조회

GET `/chatrooms`

## 파라미터
|파라미터|타입|
|------|---|
|offset|number|
|limit|number|
|name|string(optional)|
## 응답
```json
[
  {
    'chatRoomId': 'string',
    'name': 'string',
    'creator': 'string',
    'numberOfUser': 'number',
    'privateRoom': 'boolean'
  },
  ...
]
```

# 접속 중인 채팅방 목록 조회

GET `/chatrooms/connected`

## 파라미터
|파라미터|타입|
|------|---|
|offset|number|
|limit|number|

## 응답
```json
[
  {
    'chatRoomId': 'string',
    'name': 'string',
    'creator': 'string',
    'numberOfUser': 'number',
    'privateRoom': 'boolean'
  },
  ...
]
```

# 채팅방 입장
POST `/chatrooms/{chatRoomId}`

## Body
|이름|데이터 타입|설명|
|--|--|--|
|password|string(optional)|비공개 방인 경우 비밀번호|

## 응답
```json
[
  {
    sender: 'string',
    contents: 'string',
    messageTimestamp: 'timestamp' (utc-0, yyyy-MM-dd HH:mm:ss.SSS)
  },
  ...
]
``` 

### 비밀번호가 틀린 경우
403 Forbidden 에러 코드 반환

# 채팅방 나가기
PATCH `/chatrooms/{chatRoomId}`

나간 사람이 방장이라면 채팅방 닫힘

## 응답
204 No Content 응답 코드 반환

---

# 회원 가입
POST `/users/signup`

## Body
|이름|데이터 타입|설명|
|--|--|--|
|id|string|20자 이하, 중복 불가|
|password|string|비밀번호|

## 응답
201 Created 응답 코드 반환

### id 중복시
409 Conflict 응답 코드 반환

# 로그인
POST `/users/signin`
## Body
|이름|데이터 타입|설명|
|--|--|--|
|id|string|사용자 아이디|
|password|string|비밀번호|

## 응답
200 Ok 응답 코드 반환

```json
{
  'accessToken': 'string',
  'refreshToken': 'string'
}
```

# 로그아웃
POST `/users/logout`
## 응답
204 No Content 응답 코드 반환

# 토큰 재생성
POST `/users/refresh`
## Body
|이름|데이터 타입|설명|
|--|--|--|
|refreshToken|string| refresh 토큰|
## 응답
200 Ok 응답 코드 반환

```json
{
  'accessToken': 'string',
  'refreshToken': 'string'
}
```


---

추가 기능 고민
* 채팅 삭제 (방장은 전체, 개인은 자신것만)