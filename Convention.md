
## Git Commit Convention
* 커밋은 최소한의 파일 변화단위로 진행
* Intelli IDEA 아래 옵션 체크 
    * **Reformat Code** (command + option + l)
    * **Optimize Import** (ctrl + option + o)
* 기본적으로 [Udacity style](https://udacity.github.io/git-styleguide/)을 따른다.
* 영어로 작성하되 본문은 bullet 형식.
* PR convention  
  `[#issue number] feat: Udacity style`
  
## Coding Convention

### API
- [Swagger2 도입](https://swagger.io/)
- Request/Response DTO 객체를 정의해 사용한다.
- Response DTO는 다음과 같이 정의한다.
```
{
	“data”: [
		{
			…
		}, 
		{
			…
		}
	],
	“error”: [
		{
			“field”: “email”,
			“message”: “asdf”
		},
		{
			“field”: “email”,
			“message”: “asdf”
		}  // 에러 발생했을 때만 포함
	],
	“message”: “” // 성공시 필요한 메세지 있을시 첨부
}
```

### 공통 컨벤션
- 변수명은 camelCase
- 클래스와 함수 단위는 의도가 명확하고, 책임 영역이 명확하게
- **index, flag성 field 변수 지양 바람**
- Control Flow의 Body는 반드시 Block으로 감싼다.
```javascript
    if (condition) {
        return this;
    }
```

### Java
- **Stream API 적극 사용**
- [Lombok 사용](http://kwonnam.pe.kr/wiki/java/lombok) 

### JavaScript
- ES6 (ES2015+) 사용
- 가능한 Class로 만들기
- [Destructuring Assignment 사용](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment)
```javascript
    function a({data, message}) {
        data.forEach(() => {});
        console.log(message);
        return;
    }
    
    let response = {
        data: [1,2,3,4],
        message: "asdf"
    };
    a(response);
    
    [a, b] = [10, 20];
    console.log(a); // 10
    console.log(b); // 20
```
- **Arrow Function 적극 사용**
```javascript
    setTimeout(t => console.log(t), 100);
```

- **Single quote(' ') 사용**

- **Object 뒤에 trailing comma 사용 X**
```javascript
    {
        "a": 1,
        "b": 2
    }
```

- 세미콜론 붙이기