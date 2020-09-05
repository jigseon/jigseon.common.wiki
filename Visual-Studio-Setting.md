## Visual studio Setting

1. 언어팩은 영어로 사용하기

2. Tools -> Options -> Text Editor -> C/C++ -> Formatting -> Indentation
    * Within parentheses, align new lines when l type them : `Align contents to opening parenthesis` 변경

3. Debugging 환경 설정
    * visual studio와 terminal의 권한을 일치 (visual stdio가 관리자 권한이면 terminal도 관리자 권한으로 실행)
    * net 사용법
      * 연결: `net use x: \\192.168.1.100\dbg`
         * 가상머신에 c:\dbg 폴더 생성
         * dbg 폴더 속성 -> 공유 -> 공유(S)... -> 사용자 선택 -> 공유(H) -> 완료(D)
      * 해제: `net use * /delete`

   * subst 사용법
      * 연결: `subst x: c:\dbg`
      * 해제: `sbust x: /d`

    