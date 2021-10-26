Welcome to the chunhee-s-workspace-2021 wiki!

제1강

자격증 : 정보처리기사/산업기사 + sqld(데이터베이스) (+ 리눅스)

데이터베이스 : oracle DB

웹 : java, html, css, js, jsp(java server page), spring boot(frame work), react,

빅데이터 : python(프로그래밍 언어), Python Django, Crawling, RPA(자동화 처리), 브라이틱스를 활용한 데이터 분석

팀프로젝트 진행 - 협업 중요

제1장 자바프로그래밍 시작하기

javac.exe : 컴파일러

javaw.exe : 실행

java exe : 실행

컴퓨터 버전 확인 : 윈도우키 + R -> control 입력 : 제어판 실행

시스템에서 버전 확인 : 대부분 64비트

32비트 : 8 버전 사용

64비트 이상 11 버전 사용

프로세스 : 사용 중인 프로그램

멀티 프로세스 : 여러 개의 프로그램이 사용되는 것

스레드 : 최소 작업 단위

자바 오픈 소스 라이브러리 중 기억해야 할 것 : spring

프레임 워크 (frame work) : 틀에 맞춰 일한다...

<JDK 11 설치> - 64비트 시스템에 설치

oracle.com 실행 => create 개정 생성 => 폴더 생성 시 영문으로!!!!!

참고) 커맨드 창에서

cd : 경로 변경 (change directory)

cd.. : 상위 폴더로 이동

<이클립스 실행>

이클립스 설치 => https://www.eclipse.org/downloads/ => 본인 컴퓨터 사양 확인(64bit or 32bit) 후 설치

참고)

Ctrl + + 글자 크게

Ctrl + - 글자 작게

이클립스 프로젝트 관리

project : 하나의 프로그램
class : 기능
package : class를 모아둔 단위. 패키지는 2~3단계(xxx.ddd. or xxx.ddd.fff.) 정도 이름을 지정하는 것이 좋음.

이클립스 코드 실행 방법
1. Run button
2. Ctrl + F11
3. 우클릭 후 Run As => Java application 클릭

// 한 줄 주석(comment)

/*
 여러 줄 주석
  */

/** html문서(웹) 주석 */

Java의 특징

1. 플랫폼(운영체제)에 독립적
2. 객체 지향 언어
3. 멀티 스레드 지원
4. GC(garbage collection) 지원 (메모리 관리 자동) : 필요없어진 데이터를 한 곳으로 모아 메모리를 자동으로 관리해 주는 기능 지원

참고) 
변수 : 하나의 값을 저장하는 공간(저장된 값이 변할 수 있음)
상수 : 하나의 값을 저장하는 공간(한 번 저장하면 값이 고정)
배열 : 여러 개의 데이터를 모아둔 묶음
컬렉션 : 객체들만 모아서 묶음


제2장 변수와 자료형

1bit 0
1byte 00000000

프로그래밍에서는 어떠한 수자이든 0으로 나눌 수 없음.(exception 발생)

변수(variable) 선언 (값을 저장하기 위해 공간을 만듦)
타입 이름; //해당 타입의 데이터를 저장할 공간 생성
이름 = 값; //공간에 값을 저장함
타입 이름 = 값;

참고)
class 이름 정하기
-이름에 공백이 들어갈 수 없음
-숫자로 시작해서는 안됨
특수기호는 _와 $만 가능($는 가급적 사용X)
-키워드 (예약어)는 사용 불가

-자바에서는 이름을 정할 때 카멜표기법을 따른다.
-대문자로 시작, 두 단어가 합쳐진 이름이라면 두 번째 단어의 첫 번째 글자로 대문자로
ex) JavaTest

변수 이름 : 소문자로 시작, 두 개의 단어가 합쳐지면 두 번째 단어의 첫 번째 글자는 대문자로
ex) binaryNumber
어떠한 의미의 값을 저장하는지 알 수 있도록 명사형으로

상수 이름 : 모든 글자를 대문자로, 합치는 경우라면 "_"를 사용
ex) JAVA_TEST


boolean byte short char int(정수) long float double(실수)

= 저장한다, 대입한다. (오른쪽에서 왼쪽으로 저장, 대입!!!!)

1byte 00000000

리터럴 정수는 int타입이다!!
리터럴 정수가 int의 범위를 벗어나면 L/l을 붙여서 long타입임을 명시한다.

<값 처리의 원칙>
같은 종류끼리만 대입 가능
같은 종류끼리만 계산 가능
계산의 결과도 같은 종류의 값이 나와야 함
=> 원칙이 지켜지지 않는 경우라면 형(타입) 변환을 한 뒤 처리


자바 연산 시
4byte 미만의 연산은 int로 변환 후 계산
4byte 이상의 연산은 더 큰 타입으로 변환 후 계산

int + long => (long)int + long

실수 리터럴은 double타입!!!
float로 쓰고 싶다면 실수 뒤에 F를 붙이면 float데이터가 된다!!!

형 변환(type conversion)

큰거 -> 작은거 X

작은거 -> 큰거 O

byte -> short/char -> int -> long -> float -> double
