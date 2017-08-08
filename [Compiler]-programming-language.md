# Programming Language
고급 언어는 저급 언어에 비헤

1. 배우기 쉬움
1. 생산성(productivity)이 좋음
1. 이식성(portability)이 우수함
1. Debugging이 용이
1. 기계 독립적(Machine Independent)

장점을 가지고 있다.

고급 언어는 분류하는 방법은

1. 언어의 특성 및 연대별
1. 절차 언어(procedural language)와 비절차 언어(non-procedural language)
1. 블록 언어(block language)와 비블록 언어(non-block language)


등등이 있다.

언어를 특성별로 분류하게 되면

1. 수치 계산용 언어(numerically based language)
1. 사무 처리용 언어(business language)
1. 인공지능 언어(artificial intelligence language)
1. 시스템용 언어(system language)
1. 기타(etc)

가 있다.

> 절차 언어는 명령형 언어(Imperactive language)라고도 함.<br>
> 1. 명령의 순차적 실행<br>
> 2. 메모리를 표시하기 위한 변수 사용<br>
> 3. 값을 저장하기 위한 치환문 사용<br>
> 등의 특징이 있음

## Kind of Programming Language

### Numerically Based Language
1. FORTRAN
1. ALGOL
1. BASIC

### Business Language
1. COBOL

### Artificial Intelligence Language
인공지능 시스템 개발에 적합한 언어로 주로 String 간의 상호 관련을 처리하는 기호 처리,  술어 논리의 처리기능을 갖춤

1. LISP
1. PROLOG
1. SNOBOL

### System Language
OS, Compiler 등의 System Program을 개발할 때 사용하는 Language

1. C

### Another Language
1. APL(A Programming Language)
1. PASCAL
1. ADA
1. JAVA
1. PERL(Practical Extraction and Report Language)
1. PHP(Personal Hypertext Preprocessor)
1. ASP(Active Server Pages)
1. JSP(Java Server Pages)
1. HTML(HyperText Markup Language)
1. DHTML(Dynamic HyperText Markup Language)
1. JavaScript
1. Java Applet

## How to pass parameter
parameter는 정의에 기술되는 형식 매개변수(formal parameter)와

함수를 호출할 때 기술되는 실매개변수(actual parameter)가 있다.

내가 알고 있기로는

formal parameter가 argument이고, actual parameter가 parameter로 불리는 것으로 알고 있다.

전달방법으로는

1. 참조 호출(Call by reference)
1. 값 호출(Call by value)

가 있다.

참조 호출은 실제 매개변수에 매칭된 주소를 주는 것이고(주소를 이용하면 함수를 호출할 때 넘겨준 파라미터 값의 변경이 가능. 함수 안에서의 변경이 함수 밖에 영향을 끼침),

값 호출은 값 자체를 넘겨줌(참조 호출과 다르게 파라미터의 값이 변경 불가능 즉 함수를 호출한 쪽에 넘겨준 파라미터의 값 자체는 변하지 않음. 함수 안에서의 변경이 함수 밖에 영향을 끼치지 않음)

## block structure
program을 여러 단계의 block으로 나누어 작성할 수 있도록 지원

ex.

```
def function1 {
	if (a > b) {
	}
}
```

## recursion
수학적 귀납법이라고도 함.

> 자신을 정의하거나 자기 자신을 재참조하는 방법

## BNF
BNF(`Backus-Naur Form`)는 문법을 표현하는 방법 중 가장 많이 사용되는 것.

## Independence of machine
특정한 기계에 국한하지 않고 실행할 수 있는 프로그램을 작성하는 것.

## Documentation
 사람들을 이해시키기 위해 문장, 도식 등을 이용하여 문서화 하는 것.

 보통 주석(`comment`)를 개발자들이 작성하여 처리하기도 함.

## Structure of Record
 structured type의 대표적인 형으로

 1. array
 1. record

 가 있음.

## Functional Programming
계산을 수학적 함수의 평가로 취급하는 programming paradigm 중 하나.

Imperative Programming | Functional Programming
-----------------------|------------------------
상태를 변화시키는 것을 강조 | 함수의 응용을 강조
프로그램 변수의 값을 변경시킬 수 있음 | 변수나 치환문 사용 안 함

부작용을 제거함으로써,

프로그램의 동작을 이해하고 예측하기가 훨씬 쉽게 하고자 하는 것.

## Plish notation
산술식을 표기할 때 피연산자를 연산자 뒤에 놓는 표기법

ex: `a x ( b + c ) ` => `x a + b c`

## Garbage collection
메모리 관리 기법 중 하나.

프로그램이 동적으로 할당했던 메모리 영역에서 필요 없게 된 영역을 해제하는 기능.

LISP의 문제를 해결하기 위해 존 메카시가 개발.