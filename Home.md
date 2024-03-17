## [Wiki Home](https://github.com/KwangtaekJung/KwangtaekJung.github.io/wiki)

# 파이썬으로 시작하는 친절한 코딩클래스

## 1 차시[Getting Start Python]
- Chapter 1 Python 언어의 탄생
  - Python 프레임 워크
    - <img src="https://github.com/KwangtaekJung/CIC_Getting_Start_Python/assets/78452555/0acf7d3e-858d-4d33-9fcb-bd1e7612449c" width=650>
- Chapter 2 Python 구문과 실행
  - Python 문법 특징
    - 간결하고 가동성이 좋음.
      - 코드 블록을 들여쓰기로 구분하여 소소 코드가 한눈에 들어옴. -> 공동 작입이 원활하게 구현되는 특징
    - 동적(Dynamic)이다.
      - 입력한 값을 바로 출력 구문으로 호출해서 사용
      - 동적인 형(dynamic typing)과 동적인 해결(dynamic resolution of names) 사용
      - 프로그램의 크기를 크게 줄여주면서 테스트에 용이함.
    - 유니코드 제공
      - 문자열이 모두 유니코드를 나타냄
      - 한글, 한자 등의 언어 표현을 자유롭게 출력함 (값을 대입하고, 호출하는 역할)
    - 세미콜론과 역슬래쉬
      - 쉘: 코드작성 / 엔터: 다음 명령으로 이동하거나 들여쓰기 / 콜론(:): 문장 구분
      - 세미콜론(;): 명령을 끝에 붙이지 않으며, 굳이 명령의 끝에 붙여도 오류가 나진 않음.
      - 예외적으로 한 줄로 여러 개의 명령을 선언할 경우: 세미콜론으로 구분함.
      - 역슬래쉬(\): 문장이 길어질 때 다음 줄까지 구문을 잇겠다는 의미
  - Python 프로그램 설치
    - Python 파일(3.9 버전) 설치
    - Jupyter Notebook을 Python 명령을 통해 설치 후 실행
      - 명령어 창에서 pip install jupyter로 설치하는 방법과 Anaconda를 통해 설치하는 방법이 있다.


## 2 차시[기본 자료형과 연산자]
- 식별자와 키워드
  - 식별자의 정의,특징,규칙
    - 프로그램에서 식별자를 사용할 수 있는 대상=값을 저장할 수 있는 곳
    - 이름을 부여한 경우 이름로 값을 전달받아 저장됨: Name Space
    - 식별자: 프로그램 언어에서 변수,함수,모듈,배열,객체,레이블 등 식별하기 위해 붙여진 이름
  - 파이썬의 키워드
    - 방법1) `help()`
    - 방법2) 
      ```
      import keyword
      print(dir(keyword))
      print(keyword.kwlist)
      ```
  - 자료형의 정의
    - Numbers
      - ![image](https://github.com/KwangtaekJung/CIC_Getting_Start_Python/assets/78452555/01e71ba8-2d4d-4a5f-832f-f3aad1d283d9)
  - 파이썬의 Numbers
  - 파이썬의 Strings
- 연산자

## 3 차시[자료형을 이용한 자료 관리]
### Sequences
- 정의와 특징
  - 여러 값을 순서대로 늘어 놓은 것을 하나의 묶음으로 저장하는 형식
  - 문자열, 수치 등을 관리하는 기본 자료형
  - 종류: str, tuple, list
    - str='ABCE'
    - list=['P','Y','T','H','O','N']
    - tuple=(1,2,3,4)
  - 특징
    - 배열 형식: 문자열, 수치를 콤마로 나열해서 관리하는 형식
    - 인덱싱(Indexing): 배열에 저장된 자료의 위치를 참조해서 활용할 수 있음.
    - 슬라이싱: 특정 구간의 자료를 리턴할 수 있는 슬라이싱 기능을 가짐
    - 연결과 반복: 자료를 연결하거나 반복할 수 있는 +, * 연산자를 이용할 수 있음.
    - 자료확인: 인(in) 키워드를 이용하여 어떤 값이 시퀀스 자료에 속해 있는지 확인할 수 있음.
- 종류
  - String
    - 문자열의 인덱싱
    - 문자열의 슬라이싱: 저장되어 있는 인덱스의 값에 대한 새로운 값을 생성하여 리턴한다. 기존값에 영향을 주지 않음. 
    - 문자열의 반복과 합치기
    - String의 함수: 문자열 혹은 문자열 변수에 바로 이어서 점(.)을 찍은 다음 호출하여 사용

  - Tuple
    - 괄호 안 요소를 나열해 놓은 것
    - 숫자와 문자를 함께 관리하는 자료형으로 값이 Sequence임
    - 지정된 값은 변경할 수 없음.
    - Tuple의 인덱싱
      - 형태: 기본 tuple, 혼합형, nested tuple(tuple안에 또 다른 tuple로 관리되는 것)
    - Tuple의 슬라이싱
    - Tuple의 병합과 반복
      - +,* 연산자를 이용해서 문자 합치가, 반복되는 횟수처럼 Tuple 값도 병합, 반복 구현 가능
      - (1,2,3)+(4,5,6) => (1,2,3,4,5,6)
      - (1,2,3)*3 => (1,2,3,1,2,3,1,2,3)
    - Tuple의 함수

  - List
    - 파이썬의 Sequence 중 가장 많이 사용하는 자료형
    - 인덱스, 슬라이싱, 매트릭스, 병합 및 반복 연산자, 함수를 이용해서 []로 나열된 여러 개의 데이터를 감싸서 저장 및 관리
    - 자료를 얼마든지 수정할 수 있다는 장점을 지님.
    - List의 인덱싱: 기본형, 혼합형, nested 형식의 매트릭스 리스트
      - nested 형식의 매트릭스 리스트: `my_list=[[1,2], (3,4,5), [6,7,8]]`
    - List의 병합과 반복: tuple과 동일
    - 수정과 삭제 가능
      ```
      my_lsit=['cat', 'rat', 'dog', 'monkdy']
      my_list[0]='puppy'

      del my_list[0]
      ```
    - List 함수
      - list.append(obj)
      - list.insert(index, obj)
      - list.remove(obj)
      - list.sort(f)
      - list.reverse()

### Dictionary & Set
- Dictionary
  - 사전형 타입
  - 자료 대입 시 {} 안에 콤마(,)로 값을 입력하며 key:value의 형태로 선언하는 구조
  - 비정형 데이터 매핑 시 유용하게 사용
  - Dictionary의 특징
    - 정렬되지 않은(Unordered) 키-값의 쌍(key-value pair)
    - 새로운 key 값 입력 시 key 값에 해당하는 value도 함께 입력해야 함.
    - value의 값 -> 변경 가능, key값 -> 변경 불가능
    - Key 호출 시 value를 리턴하는 구조
  - Dictionary 함수
    - my_dic.values()
    - my_dic.keys()
    - my_dic.items()  => 전체 목록을 리스트 객체로 리턴
- Set
  - Python에서 {}안에 저장된 자료를 지합 연산을 활용하여 자료 추출 혹은 연산을 하고자 할 때 사용하는 자료형
  - Set의 특징
    - 중복되지 않은 요소들의 모임을 가진 집합으로 임의의 순서를 가짐
    - 공집합은 {}가 아닌 set() 함수로 만듦.({}는 Dictionary)
    - 선언은 set()의 안에 자료 넣기 or tuple()안에 데이터 대입하기 or list[]로 데이터를 입력함.
      - a=set('ABCDE123')
      - b=set(['a', 'b', 'c', 4, 5, 6])
    - 집합 연산인 차집합, 교집합, 합집합, 대칭차집합 등의 연산 구현 가능 -> 연산자를 통해서 바로 연산하거나 Set 함수를 통해 연산 가능
  - Set의 함수
    - 집합 연산
    - 요소 관리
 
## 4 차시[표준입출력]
### 표준 입력과 출력
- 표준 출력
  - print() 함수의 형식
    - end, sep, file
    - Formatting 형식: `print("[flags][width][.precision][type]"%(value))`
      - flags: %로 지정하여 포맷팅을 시작함을 알림.
      - width: 출력될 value의 전체 자리수
      - .precision: 소수 이하 자릿수를 지정함
      - type: 출력될 value의 데이터
      - value: Tuple 형식이어야 함. 포맷 string 안데 들어가 있는 서식과 1:1로 매핑되어야 함.
  - 출력 서식을 이용한 포멧팅
  - format() 함수를 이용한 출력 포맷팅
    - `S.format(*args, **kwargs)`
      - "{} - {} - {}".format('a', 'b', 'c')    ==> `'a - b - a'`
      - "{2} - {1} - {0}".format('a', 'b', 'c') ==> `'c - b - a'`
      - '{name} - {nic_name}'.format(name = "Dominico", nic_name='puppy')  ==> `'Dominico - puppy'`
      - "{0:<10} {1:5.2f}".format('apple :', 6.99)  ==> `apple :    6.99`
- 표준 입력
  - input() 함수
    - 입력 받은 모든 데이터는 return이 문자열로 이루어짐. 필요 시 변환하여 사용한다.  
      - int(input())
      - list(input())
      - intpu("a=")
- 정규식
  - 정의
    - 특정한 규칙을 가진 문자열의 집합을 표현하는데 사용하는 형식 언어
  - re 모듈
    - 문자열과 패턴이 매칭되는지와 매칭된 패턴을 포함하는 유무를 빠르게 검사하는 정규 표현식 처리 장치 제공
    - 함수를 통한 확장 문법과 함께 사용
    - `import re`
      - search(), match() 함수
        - 패턴에 맞는 문자열 조건이 있다면 match object를 리턴함. 없을 경우 None을 리턴함.
        - match 객체
      - compile() 함수
        - 자주 사용하는 패턴을 등록해서 사용함.
        - flag를 이용해서 match를 간략하게 해주는 기능
          - flag의 내용
          - <img src="https://github.com/KwangtaekJung/CIC_Getting_Start_Python/assets/78452555/057f95b7-f343-4929-925e-d81f374d64b2" width=500>
          - <img src="https://github.com/KwangtaekJung/CIC_Getting_Start_Python/assets/78452555/1e29c3f8-9fc0-41aa-a7bf-1a86c60a812b" widh=500>
        ```
        # \w = [a-zA-Z0-9_]   \s = [\t\n\r\f\v]를 포함한 공백 문자
        import re
        p = re.compile('(\w+)\s+(\w+)\s+(\w+)')
        a = p.search('abc def\ ghi')
        print(a.groups())
        ```
      - findall()
        - 검색 문자열에서 패턴과 매칭되는 모든 경우를 찾아 리스트 객체로 반환
        - 만약 match된 문자열이 없는 경우 빈 리스트를 반환한다.
      - sub() 함수
        - 패턴과 일치하는 문자열을 찾아서 변환하는 함수

 
## 5 차시[제어문]
- 조건문
  - Python 기본 구문
  - if문
  - if ~ else문
  - 다중 if ~ else문
- 반복문
  - while문
  - while ~ else문
  - for문과 for ~ else문
  - range() 한수
    - start,stop,setp size 매개 인자를 통해 숫자 범위에 대한 반복 및 특정 범위에 숫자 나열을 하도록 하는 함수
    - ex) range(0,20,4)  => 0,4,8,12,16
  - enumerate() 함수
    - 인덱스 값과 value 값을 동시에 저장 가능한 for문을 좀 더 효율적으로 사용하기 위한 Python 함수
      - enumerate([시퀀스 타입 객체], [시작값=0])
  - zip() 함수
    - 매개 인자로 여러 목록을 받아 각 목록의 요소의 Tuple에 담아 목록 저장 및 반환
    ```
    //zip()
    A = ['a', 'b', 'c']
    B = ['1', '2', '3']
    list(zip(A,B))

    [('a', '1'), ('b', '2'), ('c', '3')]
    ```
    ```
    //unzip
    d = [(1, 'a'), (2, 'b'), (3, 'c')]
    a1, b1 = zip(*d)
    print(a1)
    print(b1)

    (1, 2, 3)
    ('a', 'b', 'c')
    ```
  - items() 함수
    - dict의 내장 함수
    - 키와 값을 동시에 검색해서 리턴하는 함수

- 흐름 제어문
  - break문
  - continue  

- 중첩 for loop와 if
  - Python의 모든 구문은 inner 형식 선언 및 중첩 구조 형태를 가진다.


## 6 차시[함수]
1. 함수와 함수의 매개인자
  - 정의
    - 여러 개의 실행문으로 하나의 독립된 프로그램
    - Python 함수의 모듈화
      - 특정 기능 부분을 실행 블록으로 만들고 여러 실행 블록을 연결해서 프로그랭하는 형태
      - 별도의 파일에 정의된 함수와 데이
    - 함수의 종류
      - 라이브러리 함수
      - 사용자 정의 함수
      - Built-in 함수, 기본 함수 : Python 설치 시 기본적으로 제공하는 함수로 print(), type() 등의 함수
  - 함수의 선언과 호출
  - 함수와 매개인자
    - 매개변수(parameter): 호출된 함수에 건네 줄 초기값을 대입할 변수
    - argument: 호출할 때 전달할 값
    - 가변인자 대입
      ```
      def test(*args)
          return args
      ```
      ```
      res=test(1,2,3,4,5,6)
      print(res, type(res))   
      ```
      - 일반 인자와 가변 인자가 함수 내에 동시에 오는 경우
        - 반드시 가변 인자는 일반 인자 뒤에 와야 함.
        - 가변 인자는 마지막에 하나만 사용할 수 있음.
      - 가변 인자 대입 뒤에 **를 구현하여 파라미터 인자를 지정할 수 있음. (키워드 매개인자라고 부른다.)
        ```
        def my_f(a, *args, **kwargs)
            print('a= ', a)
            print('args= ', args)
            print('kwargs= ', kwargs)
        ```
        ```
        my_f(11)
        my_f(11, 22, 33)
        my_f(11, 22, 33, id='a13', pw=12345)
        ```
2. 람다 함수와 재귀함수
  - 람다 함수
    - 람다 대수학에서 유래된 이름으로 익명함수라고 지칭
    - 함수의 이름이 없는 함수로 Python에서는 lmabda 키워드로 익명함수를 정의하여 사용
    ```
    add=lambda x,y: x+y
    add(5,3)
    ```
    ```
    (lambda x,y,z: x*y*z)(1,2,3)  ==> 직접 바로 사용도 가능하다
    ```
    ```
    //익명함수 조건식과 반복
    a=[1,2,3]
    print([x * 2 for x in a])  ==> [2,4,6]
    print([x * 2 for x in a if x == 3])  ==> [6]
    ```
  - 고차 함수
    - 전달 인자로 다름 함수를 받는 함수
    - 함수를 매개 인자로 넘길 수 있음.
    - 다른 함수의 결과 값을 반환 가능하게 하는 함수
    - map, reduce, filter 함수가 있음.
    - 데이터를 대용량 분산 처리 구현할 때 유용하게 사용
  - 재귀 함수
  - 스코핑룰(Scoping)
    - 선언된 변수를 저장할 때 네임스페이스에 저장하고 호출될 때 네임스페이스의 영역의 우선 순위에 따라 호출되는 룰
    - 네임스페이스
      - Local: 함수 내 선선시 영역
      - Global: 함수 외부에 선언 시 영역
      - Built-in: Python에서 제공하는 함수 내 내장된 영역

## 7 차시[클래스]
1. 클래스
- 정의
  - OOP(Object Oriented Programming)
    - 객체 지향 프로그램
    - 데이터 처리를 하는 메소드들을 하나의 프로그램으로 설계하여 연동하는 객체를 중심으로 프로그램을 구현하는 언어
  - 클래스
    - 객체 지향 프로그램의 기본적인 사용자 정의 데이터 형
      - 객체: 클래스의 타입으로 선언되었을 때 vs 인스턴스: 객체가 메모리에 할당되어 실제 사용될 때
      - 객체:속성+행위 vs 클래스:변수+메소드
    - public 멤버
      - 기본적으로 모든 클래스 멤보들은 public이며, 함수들은 동적 바인딩(C++에서의 virtual 함수)임.
      - 오브젝트 함수에서 오브젝느 멤보를 접근하는 shorthand가 없음.
      - 모든 함수의 첫 인자가 self 키워드로 선언됨.
    - method object
      - 인스턴스의 속성이 소스코드 내에서 언급될 경우 -> 인터프리터는 우선 인스턴스의 클래스를 찾아봄.
      - 만약 속성이 클래스의 유효한 함수 오브젝트일 경우 -> 인스턴스 오브젝트와 함수 오브젝트를 추상 오브젝트로 packing함.
    - private member
      - 파이썬은 private 함수나 변수를 키워드를 통해 명시적으로 지원하지 않음. -> 관습적으로 더블 언더스코어(__)로 시작하는 이름은 non-public으로 취급함.
      - private 멤버의 필요성으로 인해 name mangling이라는 방법으로 private variable을 지원함.
      - __로 시작하는 모든 이름들은 "__클래스명__이름"의 형식으로 변화됨.
    - self
      - Python만의 독특한 변수
      - 모든 클래스 안에 모든 함수는 self(해당 클래스의 오브젝트를 지칭하는 연산자)를 반드시 명시
- 클래스 선언
  - 메소드에 지정하는 self
    - 첫 번째 매개 인자를 self 인수라고 부름.
    - self 인수의 의미: 객체 자신의 참조형을 가지고 있는 주소
    - 모든 메소드는 최소 self 인수를 가져야 함.
    - 객체를 통해 불려지는 메소드의 첫 번째 인수는 자동적으로 객체의 참조로 채워짐. -> self 인수를 넘겨줄 필요는 없음.
    - self를 통해 클래스 내의 멤버나 메소드를 자유롭게 호출할 수 있음.
    - <img src="https://github.com/KwangtaekJung/CIC_Getting_Start_Python/assets/78452555/3e1c8389-c2d5-431b-9fb7-2c73ab052391" width=700>

2. Class의 내장 함수
- 정의
  - Python에서 모든 class 안에서 사용할 수 있는 특별한 메소드
    - 인스턴스의 생성자(__init__)와 소멸자(__del__)
    - 연산자 오버로드
    - 인덱싱 관련 함수
  - <img src="https://github.com/KwangtaekJung/CIC_Getting_Start_Python/assets/78452555/74dab239-6aae-4083-8c33-e18df5f72e53" width=750>
- 연산자 오버로딩
  - 기존에 있는 연산자의 기능을 바꿔 중복으로 정의하는 것
  - 삼항 연산 불가
  - <img src="https://github.com/KwangtaekJung/CIC_Getting_Start_Python/assets/78452555/d9f7b4b4-30a8-4f6e-8abf-edfe945ab84c" width=700>

## 8 차시[클래스의 상속과 다향성(Polymorphism)]
1. 클래스 상속
  - 정의
    - 하나의 객체를 설계할 수 있는 구체(Concrete Class) 또는 단일 클래서를 또 다른 클래스가 기능 추가 및 변경, 특성을 추가하여 새로운 클래스를 정의하는 것
    - 상속의 특징
      - 클래스가 다른 클래스에게 상속 가능
      - 멤버 변수와 메소드를 또다른 클래스에게 그대로 전해줌.
      - 후손은 `선조클래스명.멤버`로 호출 가능
      - 내부 함수(생성자,소멸자 등)는 상속 불가
    - Python 상속의 목적
      - 코드의 재사용성, 간결성, 확장성을 제공하는 것
    - 상속 선언 방법
      ``` 
      class 후손 클래스 (선조 클래스, 선조 클래스명, ...):
           <<코드>>
      ```
      - 괄호 안에 선조 클래스명을 명시하면 된다.
      - 단일 상속과 다중 상속을 지원한다.
      - <img src="https://github.com/KwangtaekJung/CIC_Getting_Start_Python/assets/78452555/7a9790c3-c492-4e99-81ab-f1f3b352be26" width=700>
      - <img src="https://github.com/KwangtaekJung/CIC_Getting_Start_Python/assets/78452555/f3c52e8c-0447-4aae-939f-5c53176ed074" width=700>

  - 상속의 선언 방법
    - 상속 구조
  - super()
    - 명시적으로 후손 클래스에서 선조의 변수나 메소드를 가리킬 때 사용됨.
    - 후손 클래스에서 후손이 가진 값을 선조 클래스의 생성자를 호출해서 대입하고자 할 때 이용하면 됨.
    - <img src="https://github.com/KwangtaekJung/CIC_Getting_Start_Python/assets/78452555/76706e5e-89b9-4ba9-b249-df4d24ac1d62" width= 700>
  - 오버라이딩(overriding)
    - 메소드 재정의, 이미 정의되어 있는 메소드의 기능을 변경해서 새로 정의하는 것
    - 특징
      - 선조 클래스에 존재해야 한다.
      - 선조에서 선언한 메소드 명은 후손 사용 시에도 동일해야 한다.
      - 메소드의 파라미터 개수가 동일해야 한다.
      - 메소드의 리턴형이 달라도 됨.
      - <img src="https://github.com/KwangtaekJung/CIC_Getting_Start_Python/assets/78452555/4fccdbea-2c4b-4301-8e2a-1afb374a8057" width=700>
  - 다중 상속
    - 다중 상속의 특징
      - 2개 이상의 부모가 같은 메소드를 가질 경우, 먼저 정의된 선조의 메소드가 호출됨.
2. 다형성
  - 정의
    - 어떤 한 요소에 여러 개념을 넣어 놓은 것
    - 일반적인 오버라이딩이나 오버로딩을 의미함.
    - <img src="https://github.com/KwangtaekJung/CIC_Getting_Start_Python/assets/78452555/bd22b79e-e747-4ca2-88ea-ca59e5bbe66e" width=700>
    - 다형성의 특징
      - 상속 관계의 클래이스이ㅕㄴ서 후손 클래스 객체에서 작돟마.
      - 후손 클래스 객체의 메소드 호출은 선조 클래스 유형의 변수를 통해야 하며 호출된 메소드는 선조 클래스의 멤버임.
  - 추상화
    - <img src="https://github.com/KwangtaekJung/CIC_Getting_Start_Python/assets/78452555/c89a7dae-cb87-4321-b054-d284b199faa7" width=500>
    - <img src="https://github.com/KwangtaekJung/CIC_Getting_Start_Python/assets/78452555/62b2a393-4e31-471b-902e-2d4e51d1187e" width=600>
    - <img src="https://github.com/KwangtaekJung/CIC_Getting_Start_Python/assets/78452555/c5300b22-2636-4d8e-91b2-9b8e9c2db5d5" width=600>
    - 추상 클래스
      - 1개 이상의 추상 메소드를 가진 클래스
      - 인스턴스 생성이 불가능하고, 상속을 통해 후손 클래스는 추상 메소드를 구현해야 함.
      - ABCMeta
        - Abstract Base Classes Meta Class의 줄임말.
        - 추상 클래스를, 메타 클래스를 이용해서 만들기 위해 선언됨.
      - @abstractmethod
        - 추상 메소드의 속성과 정의를 선언하는데 사용됨.
        - `from abc import abstractmethod, ABCMeta`
    - @의 사용
      - `@abstractmethod`: 메소드를 추상 메서드로 지정함.
      - `@property`: 메소드를 변수로 호출할 수 있도록 지정함.
      - `@staticmethod`: 정적 메소드로 선언
      - `@classmethod`: 클래스 인스턴스 메소드로 선언
    - <img src="https://github.com/KwangtaekJung/CIC_Getting_Start_Python/assets/78452555/f9618026-b933-4887-abbc-bfbcb6dace62" width=700>
    - <img src="https://github.com/KwangtaekJung/CIC_Getting_Start_Python/assets/78452555/e004752d-7329-4728-80f8-6b163fadef73)" width=400>
3. Exception handling
  - 정의
    - 에러를 잡고 처리하는 방법
    - <img src="https://github.com/KwangtaekJung/CIC_Getting_Start_Python/assets/78452555/4ec30d79-79cb-4aac-afc6-2ba6cfe833ed" width=500>
    - 예외의 특징
    - Exception Handling
      - <src img="https://github.com/KwangtaekJung/CIC_Getting_Start_Python/assets/78452555/60144538-b22c-4079-99d7-33b4fb5d32a9" width=500>
    - 사용자 Exception
      - raise를 이용하여 객체를 호출한다.
      - <img src="https://github.com/KwangtaekJung/CIC_Getting_Start_Python/assets/78452555/63d86862-a756-448b-8fea-2126be555400" width=600>


## 9 차시[모듈]
1. 모듈
  - 파이썬의 모듈
    - Code를 담고 있는 파이썬 파일
    - Python에 함수, 클래스 전역 변수 등과 함께 다른 Object들의 Group을 정의함.
    - 거의 대부분 Python source code를 포함하지만 Compile된 C, C++ object file도 있으며 동일한 방식으로 사용됨.
    - 폴더로 묶여 있다면 패키지 구현 가능
    ```
    import sys
    dir(sys)
    sys.path
    ```
      - DLLs: 파이썬이 실행하는 부분과 응용 프로그램 확장형 모듈을 추가할 수 있는 라이브러리 형식 제공
      - include: C언어에서 제공한 헤더 파일을 참조해서 사용할 수 있게끔 구현
      - Lib: 확장자 py와 package로 구현됨.
        - datetime.py 모듈 살펴보기
          ```
          import datetime
          dir(datetime)  ==> __all__ 목록과 dir 목록 속 내용이 동일함을 확인할 수 있다.
          ```
      - site-packages: import를 자동으로 사용할 수 있는 라이브러리와 추가적으로 설치된 라이브러리 확인 가능
      - __pychche__: Python이 compile된 모듈들을 제공함.
    - 모듈을 사용하는 이유
      - 연관성이 있는 모듈만을 load하여 프로그램 시작 시간을 줄임.
      - 필요한 모듈을 손쉽게 추가하여 사용할 수 있음.
      - 별도의 네임스페이스를 가져 독립적으로 작업 가능
        - 같은 이름의 파일이 package 이름으로 구분하여 충돌 문제 최소화
      - python 자체 관리를 용이하게 함.
        - 대부분의 표준 python 함수들은 language의 core 내 build되지 않고 필요 시 load될 수 있도록 특정 modules를 통헤 제공됨.

    - 모듈의 사용
      - ![image](https://github.com/KwangtaekJung/CIC_Getting_Start_Python/assets/78452555/5be1c91b-e847-4af6-b74b-75d7c5fd9ff9)
      - 현재 python의 기본 module 검색 경로는 import sys를 통해 sys.path로 편히라게 확인 가능함.
        - Window의 경우 python path 레지스트리 변수로 확인 가능
  - sys 모듈
    - Phthon 인터프리터와 관련된 정보와 기능을 제공하는 module
    - 모듈을 import 하는 방법
      - `import 모듈명`
        - Package가 있을 경우 => `import package.모듈명`으로 호출됨.
      - `from 모듈명 import 컴포넌트, 컨포넌트...`
        - 모듈 내 import로 지정한 컴포넌트들을 현재의 네임 스페이스로 로딩이 됨.
      - `import 모듈명 as 새 모듈명` 또는 `from 모듈명 import 컴포넌트 as 새 컴포넌트`
        - 모듈이나 컴포넌트를 로딩하면서 이름을 변경시키는 것
        - 네임 스페이스 충돌을 방지하거나 긴 이름에 대한 대처
        - 컨포넌트
          - 여러 개의 프로그램 함수들을 모아 하나의 특정한 기능을 수행할 수 있도록 구성한 작은 기능적 단위
          - Module 안 클래스나 함수를 다른 이름으로 별칭을 줘서 사용 시 구현
      - from import 구문
      - import as 또는 from import as 구문
    - 사용자 라이브러리 생성 추가 후 import 구현하기
      - ![image](https://github.com/KwangtaekJung/CIC_Getting_Start_Python/assets/78452555/fe9bea4d-1018-48c2-b8da-5697ef95bc7a)
        ```
        sys.path.append("C"\\mylib")
        sys.path
        import mypackage.my
        dir(mypackage)
        dir(mypackage.my)
        mypackage.my.pi
        mypackage.my.area(5)
        ```
        ```
        from mypackage.my import pi
        dir()   ==> pi가 목록에 추가되어 있다.
        pi
        from mypackage.my import pi as mypi
        dir()
        mypi
        ```
      - import sys path에서 append를 할 경우
        - 전혀 다른 경로에 있는 package이기 때문에 python 실행 때마다 append 필요
      - 전역으로 심고 import를 하고 싶은 경우
        - Python 폴더 > Lib > site-packages > mypackage 복사 후 붙여 넣기
    - Python의 namespace
      - namespace
        - Python에서 제공하는 전체 module은 help('modules')의 명령으로 확인 가능
        - 구분자들과 objects들을 매핑시켜 줄 경우 보통 dictionary로 표현됨.
        - https://docs.python.org/3/library
      - __builtins__: 주어진 모듈 내 정의된 name들의 리스트를 반환하는 내장 함수
        - `print(dir(__builtins__)`
      - `locals()`
      - `globals()`
      - `print(help(dir))`  => `dir.__doc__`의 내용과 동일
2. 수학 함수 모듈과 datetime 모듈
  - math 모듈: (print(dir(math))
  - random 모듈
  - decimal 모듈
    - 값을 이진수로 변환한 후 정규화하여 다시 정형화된 형식으로 표현함.
      - 결과값이 오버플로우 될 경우: 무한대 값
      - 결과값이 언더플로우 될 경우: 비정상값 또는 0이 됨.
    - 진법 변환 에러에 대한 정확한 결과값을 얻을 수 있음.
      - <img src="https://github.com/KwangtaekJung/CIC_Getting_Start_Python/assets/78452555/a356fa0d-e985-4a03-8489-837e4908a5fd" width=600>
      - <img src="https://github.com/KwangtaekJung/CIC_Getting_Start_Python/assets/78452555/69f3e91f-02c3-4e4b-99a3-3ddf61474a76" width=650>
    - decimal.DefaultContext
    - decimal.BasicContext
    - decimal.ExtendedContext
  - datetime 모듈 (from datetime import date, time, datetime, timedelta)
    - date 클래스
    - time 클래스 
    - datetime 클래스
    - timedelta 클래스: 두 날짜 혹은 시간 사이의 기간을 표현함.
    - zoneinfo 모듈
      - <img src="https://github.com/KwangtaekJung/CIC_Getting_Start_Python/assets/78452555/34289974-3ef7-4cad-8e44-543e09106f41" width=600>
    - calenda 모듈



## 10 차시[Os 모듈과 파일 입출력]
