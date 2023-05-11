# WebSocket STOMP documentation

* License: [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0)
* Default content type: [application/json](https://www.iana.org/assignments/media-types/application/json)

메시지 전송을 위한 WebSocket STOMP 명세

연결시 Authorization 헤더에 jwt 토큰을 추가해야 한다.


## Table of Contents

* [Servers](#servers)
  * [api](#api-server)
* [Operations](#operations)
  * [PUB /queue/message/$chatRoomId](#pub-queuemessagechatroomid-operation)
  * [SUB /chat/$chatRoomId](#sub-chatchatroomid-operation)

## Servers

### `api` Server

* URL: `ws://localhost:8080/ws`
* Protocol: `ws`



## Operations

### PUB `/queue/message/$chatRoomId` Operation

*메시지 발신*

* Operation ID: `sendMessage`

#### Message 채팅 데이터 `chatData`

*채팅 데이터에 대한 정보*

* Content type: [application/json](https://www.iana.org/assignments/media-types/application/json)

##### Payload

| Name | Type | Description | Value | Constraints | Notes |
|---|---|---|---|---|---|
| (root) | object | - | - | - | **additional properties are allowed** |
| sender | string | 전송자 ID | - | - | - |
| contents | string | 채팅 내용 | - | - | - |
| messageTimestamp | string | 채팅 입력 시간 | - | format (`yyyy-MM-dd HH:mm:ss.SSS`) | - |

> Examples of payload _(generated)_

```json
{
  "sender": "user123",
  "contents": "hi~",
  "messageTimestamp": "2023-05-10 23:11:00.000"
}
```



### SUB `/chat/$chatRoomId` Operation

*메시지 수신*

* Operation ID: `receiveMessage`

#### Message 채팅 데이터 `chatData`

*채팅 데이터에 대한 정보*

* Content type: [application/json](https://www.iana.org/assignments/media-types/application/json)

##### Payload

| Name | Type | Description | Value | Constraints | Notes |
|---|---|---|---|---|---|
| (root) | object | - | - | - | **additional properties are allowed** |
| sender | string | 전송자 ID | - | - | - |
| contents | string | 채팅 내용 | - | - | - |
| messageTimestamp | string | 채팅 입력 시간 | - | format (`yyyy-MM-dd HH:mm:ss.SSS`) | - |

> Examples of payload _(generated)_

```json
{
  "sender": "user123",
  "contents": "hi~",
  "messageTimestamp": "2023-05-10 23:11:00.000"
}
```



