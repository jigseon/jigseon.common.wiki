https://www.guru99.com/test-case.html

# How to Write Test Cases: Sample Template with Examples

## Test Scenario Vs Test Case
테스트 시나리오들은 테스트 케이스보다 더 모호하고, 더 넓은 범위의 가능성들을 다룬다. 

* 테스트 시나리오 : 로그인기능점검
	* Test Case 1 : 적법한 사용자 아이디와 패스워드로 로그인했을 때 결과 확인
	* Test Case 2 : 부적절한 사용자 아이디와 패스워드로 로그인햇을때 결과 확인
	* Test Case 3 : 사용자 ID가 Empty이고 로그인버튼이 눌렷을 때 결과 확인


## How to Write Test Cases in Manual Testing

로그인 기능확인하는 테스트 시나리오에 대한 테스트 케이스를 만들어 보자

* Step 1) 시나리오를 설명하는 간단한 테스트 케이스는 아래와 같을 것이다.

|Test Case # | Test Case Description|
|-|-|
|1|적절한 이메일과 패스워드를입력 했을때 response 확인|

* Step 2) 테스트 케이스를 실행하기 위해, 당신은 Test Data가 필요하다. 이를 아래처럼 추가하자.

|Test Case #|Test Case Description|Test Steps|Test Data|
|-|-|-|-|
|1|적절한 이메일과 패스워드를 입력 했을 때 response 확인|1) 이메일 주소 입력<br/>2)패스워드 입력<br/>3) Sign 버튼 클릭|Emain:guru99@emain.com <br/>Password :asdfasfsadf
