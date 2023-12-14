# 📜 API 명세
### 작성자 : 임미선

- API 명세 간단 표
    
    
    | 🧑‍💻 구현 담당 | 🔨 기능 | 📜설명 | 🛠️ 메소드 | 🛋️ REST API URL | ✅ 완성 여부 |
    | --- | --- | --- | --- | --- | --- |
    | 이지호  | 로그인 | 소셜 로그인 아닌, 앱 내 자체 로그인 기능입니다. | POST | /api/login | ✅ |
    | 이지호  | 회원가입 | 사용자 테이블에 새로운 사용자 정보(userId, userPw)를 추가합니다. | POST | /api/signup | ✅ |
    | 이지현  | 전시 목록 불러오기 | api 데이터 중, 항목이 ‘전시’인 컬럼만 가져옵니다. | GET | /api/events/exhibitions | ✅ |
    | 이지현  | 콘서트 목록 불러오기 | api 데이터 중, 항목이 ‘콘서트’인 컬럼만 가져옵니다. | GET | /api/events/concerts | ✅ |
    | 이지현  | 뮤지컬 목록 불러오기 | api 데이터 중, 항목이 ‘뮤지컬’인 컬럼만 가져옵니다. | GET | /api/events/musicals | ✅ |
    | 이지현  | 연극 목록 불러오기 | api 데이터 중, 항목이 ‘연극’인 컬럼만 가져옵니다. | GET | /api/events/plays | ✅ |
    | 이지현  | 글 작성 | 행사 제목과 위치(주소 혹은 위도경도), 태그, 내용을 전송하여 테이블에 추가합니다. | POST | /api/post/write | ✅ |
    | 이지현  | 글 목록 | 작성돼있는 글 목록을 가져옵니다. | GET | /api/post/list | ✅ |
    | 이지호  | 행사 찜 | 현재 로그인한 유저의 아이디와 찜한 행사의 URL을 찜목록 테이블에 추가합니다. | POST | /api/user/favorites | ✅ |
    | 이지호  | 찜 목록 | 현재 로그인한 유저가 찜한 행사의 컬럼만 가져옵니다. | POST | /api/user/favorites/list | ✅ |
    | 이지호  | 닉네임 설정 | 회원가입을 끝낸 유저가 로그인할 시, 닉네임이 없는 경우 닉네임을 설정합니다. | POST | /api/user/nickname | ✅ |
    - error handle에 따른 response output 추후 수정사항
        - 찜 목록의 특정 행사가 행사 데이터에서 삭제된 경우
        - 글 목록 삭제의 경우, 현재 각 글에 index가 없어 특정하기 어려움
        - 소셜 로그인의 경우 DB 구조 수정 필요

---

## POST /api/login, /api/login/kakao, /api/login/naver

- 소셜 로그인 아닌, 앱 내 자체 로그인 기능입니다.

ℹ️ **request input**

```jsx
{
	userId: id,
	userPw: pw
}
```

🆗 **response output**

- STATUS 200 : 성공적인 응답

```jsx
{
	status: "success",
	data: {
		result: "true", // DB에 아이디가 없는 경우엔 "false"
		token: JWT
	}
}
```

- STATUS 400 : 잘못된 요청
    - 아이디나 비밀번호 필드가 존재하지 않음

```jsx
{
	status: "fail",
	data: {
		msg: "아이디, 비밀번호를 다시 확인해주세요."
	}
}
```

- STATUS 500 : 서버 오류

```jsx
{
	status: "error",
	msg: "서버 오류 발생"
}
```

## POST /api/login/status, /api/login/kakao/status, /api/login/naver/status

- 현재 로그인된 상태인지 판단합니다.

ℹ️ **request input**

```jsx
{
	userToken: <JWT>
}
```

🆗 **response output**

- STATUS 200 : 성공적인 응답

```jsx
{
	status: "success",
	data: {
		result: "true", // DB에 아이디가 없는 경우엔 "false"
		id: id
	}
}
```

```jsx
{
	status: "fail",
	data: {
		result: "false",
		msg: <JWT 만료 메시지>
	}
}
```

- STATUS 500 : 서버 오류

```jsx
{
	status: "error",
	msg: "서버 오류 발생"
}
```

## POST /api/auth/status

- 현재 보유한 토큰이 유효한지 판단합니다.

ℹ️ **request input**

```jsx
{
	userToken: <JWT>
}
```

🆗 **response output**

- STATUS 200 : 성공적인 응답
    - 현재 보유한 토큰이 유효한 경우
        
        ```jsx
        {
        	status: "success",
        	msg: "valid"
        }
        ```
        
    - 현재 보유한 토큰이 유효하지 않은 경우
        
        ```jsx
        {
        	status: "success",
        	msg: "invalid"
        }
        ```
        
- STATUS 500 : 서버 오류

```jsx
{
	status: "error",
	msg: "서버 오류 발생"
}
```

## POST /api/signup

- 사용자 테이블에 새로운 사용자 정보(userId, userPw)를 추가합니다.

ℹ️ **request input**

```jsx
{
	userId: id,
	userPw: pw
}
```

🆗 **response output**

- STATUS 200 : 성공적인 응답

```jsx
{
	status: "success",
	data: null
}
```

- STATUS 500 : 서버 오류

```jsx
{
	status: "error",
	msg: "서버 오류 발생"
}
```

## POST /api/signup/check/id/valid

- 아이디 중복 검사

ℹ️ **request input**

```jsx
{
	userId: id // 아이디 유효성 체크(중복 검사) 할때는 userId만 사용한다.
}
```

🆗 **response output**

- STATUS 200 : 성공적인 응답

```jsx
{
	status: "success",
	data: null
}
```

```jsx
{
	status: "success",
	data: {
		msg: "중복된 아이디 입니다. 다시 시도해주세요"
	}
}
```

- STATUS 500 : 서버 오류

```jsx
{
	status: "error",
	msg: "서버 오류 발생"
}
```

## GET /api/events/<event_name>

- api 데이터 중, 항목이 ‘<event_name>’인 컬럼만 가져옵니다.
    - <event_name> : ‘exhibitions’, ‘concerts’, ‘musicals’, ‘plays’

ℹ️ **request input**

```jsx
null
```

🆗 **response output**

- STATUS 200 : 성공적인 응답

```jsx
{
	status: "success",
	// JSON
	data: [ 
		{
			title: title,
			location: location,
			startDate: startDate,
			endDate: endDate,
			time: price,
			src: src
		}
		...,
		{},
		...
	]
}
```

- STATUS 500 : 서버 오류

```jsx
{
	status: "error",
	msg: "서버 오류 발생"
}
```

## POST /api/events/theme/list

- 특정 테마코드 전송 시, 테마 코드에 해당하는 행사 목록을 반환합니다.

ℹ️ **request input**

```jsx
{
	themeCode: themeCode // ex: **0001**
}
```

🆗 **response output**

- STATUS 200 : 성공적인 응답

```jsx
{
	status: "success",
	// JSON
	data: [ 
		{
			category: category, // 연극, ...
			title: title,
			location: location,
			startDate: startDate,
			endDate: endDate,
			time: price,
			src: src, // 포스터 url
			theme: theme // ex: **0001**, 0004, 0041
		}
		...,
		{},
		...
	]
}
```

- STATUS 500 : 서버 오류

```jsx
{
	status: "error",
	msg: "서버 오류 발생"
}
```

## POST /api/event/theme

- 테마 코드 배열을 전송하고, 각 테마 코드를 테마명으로 변환한 후 배열로 반환합니다.

ℹ️ **request input**

```jsx
{
	themeArray: Array // ex: ["0003", "1002", "2001", "2002", "2003", "4001"]
}
```

🆗 **response output**

- STATUS 200 : 성공적인 응답

```jsx
{
	status: "success",
	data: {
		themeArray: Array // ex: ["설레임", "겨울", "혼자", "K-POP"]
	}
}
```

- STATUS 500 : 서버 오류

```jsx
{
	status: "error",
	msg: "서버 오류 발생"
}
```

## POST /api/post/write

- 행사 제목과 위치(주소), 태그, 내용을 전송하여 테이블에 추가합니다.

ℹ️ **request input**

```jsx
{
    userId: id,
    title: title,
    date: date
    location: location,
    tag: tag, // 0, 1, 2, 3
    content: content
}
```

🆗 **response output**

- STATUS 200 : 성공적인 응답

```jsx
{
	status: "success",
	data: null
}
```

- STATUS 400 : 잘못된 요청
    - 작성하지 않은 란이 존재함

```jsx
{
	status: "fail",
	data: {
		msg: "글 작성에 실패했습니다. 다시 시도해주세요."
	}
}
```

- STATUS 500 : 서버 오류

```jsx
{
	status: "error",
	msg: "서버 오류 발생"
}
```

## GET /api/post/list

- 작성돼있는 글 목록을 가져옵니다.

ℹ️ **request input**

```jsx
null
```

🆗 **response output**

- STATUS 200 : 성공적인 응답

```jsx
{
	status: "success",
	// JSON
	data: [ 
		{
	    userId: id,
	    title: title,
	    date: date
	    location: location,
	    tag: tag, // 0, 1, 2, 3
	    content: content
		},
		...,
		{},
		...
	]
}
```

- STATUS 500 : 서버 오류

```jsx
{
	status: "error",
	msg: "서버 오류 발생"
}
```

## POST /api/user/favorites

- 현재 로그인한 유저의 아이디와 찜한 행사의 정보를 찜목록 테이블에 추가합니다.

ℹ️ **request input**

```jsx
{
	userId: id,
	event: {
		title: title,
		location: location,
		startDate: startDate,
		endDate: endDate,
		time: time,
		price: price,
		src: src
	}
}
```

🆗 **response output**

- STATUS 200 : 성공적인 응답

```jsx
{
	status: "success",
	data: null
}
```

- STATUS 400 : 잘못된 요청
    - 현재 로그인하지 않은 상태 ex) id가 존재하지 않음

```jsx
{
	status: "fail",
	data: {
		msg: "행사 찜하기에 실패했습니다. 다시 시도해주세요."
	}
}
```

- STATUS 500 : 서버 오류

```jsx
{
	status: "error",
	msg: "서버 오류 발생"
}
```

## POST /api/favorites/list

- 현재 로그인한 유저가 찜한 행사의 컬럼만 가져옵니다.

ℹ️ **request input**

```jsx
{
	userId: id
}
```

🆗 **response output**

- STATUS 200 : 성공적인 응답

```jsx
{
	status: "success",
	// JSON
	data: [
		{
			title: title,
			location: location,
			startDate: startDate,
			endDate: endDate,
			time: price,
			src: src
		},
		...,
		{},
		...
	]
}
```

- STATUS 400 : 잘못된 요청
    - 현재 로그인하지 않은 상태 ex) id가 존재하지 않음

```jsx
{
	status: "fail",
	data: {
		msg: "찜목록 불러오기에 실패했습니다. 다시 시도해주세요."
	}
}
```

- STATUS 500 : 서버 오류

```jsx
{
	status: "error",
	msg: "서버 오류 발생"
}
```

## POST /api/user/nickname/status

- 로그인 후, 현재 유저에게 닉네임이 존재하는지 알아냅니다.

ℹ️ **request input**

```jsx
{
	userId: id,
	userType: <가입유형: "KAKAO", "NAVER", "USER">
}
```

🆗 **response output**

- STATUS 200 : 성공적인 응답

```jsx
{
	status: "success",
	data: {
		exist: "true",
		nickname: nickname
	}
}
```

```jsx
{
	status: "success",
	data: {
		exist: "false"
	}
}
```

- STATUS 500 : 서버 오류

```jsx
{
	status: "error",
	msg: "서버 오류 발생"
}
```

## POST /api/user/nickname

- 회원가입을 끝낸 유저가 로그인할 시, 닉네임이 없는 경우 닉네임을 설정합니다.

ℹ️ **request input**

```jsx
{
	userId: id,
	userType: <가입유형>,
	nickname: nickname (사용자가 입력한 닉네임)
}
```

🆗 **response output**

- STATUS 200 : 성공적인 응답

```jsx
{
	status: "success",
	data: {
		nickname: nickname
	}
}
```

- STATUS 500 : 서버 오류

```jsx
{
	status: "error",
	msg: "서버 오류 발생"
}
```