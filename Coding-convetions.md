## C/C++ Coding convetions

1. 모든 라인은 `80라인`을 넘지 않는다.

2. 함수 구현
    * (cpp)에서 최소한 `/// @brief`를 추가한다.

3. 지역변수와 class 멤버변수
     * 지역변수와 class 멤버변수를 구분하기 위해 class 멤버변수는 항상 `_name` 처럼 `underscore`를 추가한다.

4. `NULL`과 `nullptr`의 구분
     * `NULL`과 `nullptr`은 다르므로 `nullpoin`를 사용할때는 `NULL` 보다는 `nullptr`을 사용한다.

5. if 조건부 체크
     * 조건은 항상 명시적으로 표기하고 `value`는 항상 왼쪽에 표기한다.
     * `false`로 체크하는것보다 `true`로 통일 하는 것이 좋다.

6. `bool`, `BOOL`, `BOOLEAN`의 타입을 절대 혼용해서 사용하지 않는다.

7. 주석
    * 주석은 `/* */`이 아닌 `//` or `///`을 사용한다.
        * e.g
          ```c++
          ///
          /// description
          ///
          function();

          function(); // descrption
          ```